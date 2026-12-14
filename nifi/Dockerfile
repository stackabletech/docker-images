# syntax=docker/dockerfile:1.16.0@sha256:e2dd261f92e4b763d789984f6eab84be66ab4f5f08052316d8eb8f173593acf7
# check=error=true;skip=InvalidDefaultArgInFrom

ARG GIT_SYNC_VERSION

FROM oci.stackable.tech/sdp/git-sync/git-sync:${GIT_SYNC_VERSION} AS git-sync-image

FROM local-image/shared/logback AS patched-logback

FROM local-image/java-devel AS nifi-builder

ARG PRODUCT_VERSION
ARG RELEASE_VERSION
ARG STACKABLE_USER_UID
ARG TARGETARCH
ARG CDXGEN_NODEJS_VERSION
ARG CDXGEN_SPEC_VERSION
ARG CDXGEN_VERSION

RUN <<EOF
microdnf update
microdnf clean all
rm -rf /var/cache/yum

# Install Node and cdxgen to create the SBOM of the NiFi frontend (npm) dependencies.
# The CycloneDX Maven plugin only covers the Java dependencies.
# cdxgen requires Node >= 24 and is unrelated to the Node version that the
# frontend-maven-plugin downloads for the actual build, so it gets its own Node
# installation in /opt/node-cdxgen and is invoked with that prepended to PATH.
# -fsSL is not needed: the shared /root/.curlrc sets location, fail, silent and show-error.
ARCH="${TARGETARCH/amd64/x64}"
mkdir -p /opt/node-cdxgen
curl "https://repo.stackable.tech/repository/packages/node/node-v${CDXGEN_NODEJS_VERSION}-linux-${ARCH}.tar.xz" | \
    tar --extract --xz --directory=/opt/node-cdxgen --strip-components=1
# --ignore-scripts keeps the install scripts of (transitive) dependencies from running.
# --before only resolves versions published at least 7 days ago, including the transitive ones,
# so that a freshly published malicious version is not picked up before it is taken down.
PATH="/opt/node-cdxgen/bin:$PATH" npm install --global --ignore-scripts --before="$(date --utc --date='-7 days' --iso-8601=seconds)" "@cdxgen/cdxgen@${CDXGEN_VERSION}"
EOF

USER ${STACKABLE_USER_UID}
WORKDIR /stackable

COPY --chown=${STACKABLE_USER_UID}:0 nifi/stackable/patches/patchable.toml /stackable/src/nifi/stackable/patches/patchable.toml
COPY --chown=${STACKABLE_USER_UID}:0 nifi/stackable/patches/${PRODUCT_VERSION} /stackable/src/nifi/stackable/patches/${PRODUCT_VERSION}
COPY --chown=${STACKABLE_USER_UID}:0 --from=git-sync-image /git-sync /stackable/git-sync
COPY --chown=${STACKABLE_USER_UID}:0 --from=patched-logback /stackable/.m2/repository /stackable/patched-logback-libs

RUN <<EOF
mkdir -p /stackable/.m2/repository
cp -r /stackable/patched-logback-libs/* /stackable/.m2/repository

# This used to be located in /bin/stackable-bcrypt.jar. We create a softlink for /bin/stackable-bcrypt.jar in the main container for backwards compatibility.
curl 'https://repo.stackable.tech/repository/m2/tech/stackable/nifi/stackable-bcrypt/1.0-SNAPSHOT/stackable-bcrypt-1.0-20240508.153334-1-jar-with-dependencies.jar' \
    -o /stackable/stackable-bcrypt.jar

cd "$(/stackable/patchable --images-repo-root=src checkout nifi ${PRODUCT_VERSION})"

ORIGINAL_VERSION=$(mvn "org.apache.maven.plugins:maven-help-plugin:${HELP_MAVEN_PLUGIN_VERSION}:evaluate" -Dexpression=project.version -q -DforceStdout)
NEW_VERSION="${PRODUCT_VERSION}-stackable${RELEASE_VERSION}"

mvn "org.codehaus.mojo:versions-maven-plugin:${VERSIONS_MAVEN_PLUGIN_VERSION}:set" -DnewVersion=$NEW_VERSION

# Create snapshot of the source code including custom patches
tar -czf /stackable/nifi-${NEW_VERSION}-src.tar.gz .

# Some modules were moved to optional build profiles, so we need to add `include-hadoop` to get `nifi-parquet-nar` for example.
# We enable "include-sql-reporting" to be able to publish NiFi status information based on the results of a user-specified SQL query,
# see https://github.com/stackabletech/docker-images/issues/1608.
mvn \
    clean install \
    -Dmaven.javadoc.skip=true \
    -DskipTests \
    --activate-profiles include-hadoop,include-hadoop-aws,include-hadoop-azure,include-hadoop-gcp,include-sql-reporting

# Copy the binaries to the /stackable folder
mv nifi-assembly/target/nifi-${NEW_VERSION}-bin/nifi-${NEW_VERSION} /stackable/nifi-${NEW_VERSION}

# Copy the SBOM as well
sed -i "s/${NEW_VERSION}/${ORIGINAL_VERSION}/g" nifi-assembly/target/bom.json
mv nifi-assembly/target/bom.json /stackable/nifi-${NEW_VERSION}/nifi-${NEW_VERSION}.cdx.json

# Get a list of NARs
export NARS=$(ls /stackable/nifi-${NEW_VERSION}/lib/*.nar | awk -F '/' '{ print $5 }' | sed "s/\-${NEW_VERSION}.nar\$//g")
# Get a list of SBOMs
find . -name bom.json > bomlist.txt

for nar in $NARS; do
    # Try to find the NAR in the list of SBOMs
    match=$(grep "\/$nar\/target\/bom.json" bomlist.txt || true)
    if [[ -n "$match" ]]; then
        # Copy the SBOM of the NAR
        cp "$match" "/stackable/nifi-${NEW_VERSION}/$nar.cdx.json"
    fi
done

# Create the SBOM for the frontend, which is an npm project and therefore not covered by
# the CycloneDX Maven plugin.
# --required-only drops the devDependencies.
# --no-babel is required in combination with --required-only: the babel based usage
#   analysis marks every package as optional unless it is imported directly, which would
#   also drop all transitive runtime dependencies.
# --project-version is passed because the frontends declare a placeholder version
#   upstream.
(
  cd nifi-frontend/src/main/frontend
  PATH="/opt/node-cdxgen/bin:$PATH" cdxgen \
    --type js \
    --required-only \
    --no-babel \
    --spec-version "${CDXGEN_SPEC_VERSION}" \
    --project-version "${ORIGINAL_VERSION}" \
    --output "/stackable/nifi-${NEW_VERSION}/nifi-frontend-${NEW_VERSION}.cdx.json"
)

# Remove sources
(cd .. && rm -r ${PRODUCT_VERSION})

# Remove generated docs in binary
rm -rf /stackable/nifi-${NEW_VERSION}/docs

# Set correct permissions
chmod -R g=u /stackable
EOF

FROM local-image/java-devel AS nifi-iceberg-bundle-builder

ARG NIFI_ICEBERG_BUNDLE_VERSION
ARG PRODUCT_VERSION
ARG STACKABLE_USER_UID

USER ${STACKABLE_USER_UID}
WORKDIR /stackable

COPY --chown=${STACKABLE_USER_UID}:0 nifi/nifi-iceberg-bundle/stackable/patches/patchable.toml /stackable/src/nifi/nifi-iceberg-bundle/stackable/patches/patchable.toml
COPY --chown=${STACKABLE_USER_UID}:0 nifi/nifi-iceberg-bundle/stackable/patches/${NIFI_ICEBERG_BUNDLE_VERSION} /stackable/src/nifi/nifi-iceberg-bundle/stackable/patches/${NIFI_ICEBERG_BUNDLE_VERSION}

RUN <<EOF
mkdir -p /stackable

# Only build nifi-iceberg-bundle in case it is needed/supported
if [[ -n "${NIFI_ICEBERG_BUNDLE_VERSION:-}" ]] ; then
    cd "$(/stackable/patchable --images-repo-root=src checkout nifi/nifi-iceberg-bundle ${NIFI_ICEBERG_BUNDLE_VERSION})"

    # Create snapshot of the source code including custom patches
    tar -czf /stackable/nifi-iceberg-bundle-${NIFI_ICEBERG_BUNDLE_VERSION}-src.tar.gz .

    sed -i -e "s/{{ NIFI_VERSION }}/${PRODUCT_VERSION}/g" pom.xml

    # We need "-Denforcer.skip=true", as the Maven version is too old.
    # "-DincludeProvidedScope=false" keeps the provided dependencies (e.g. Jetty, which the NiFi
    # framework supplies) out of the per-NAR SBOMs, so that they only list what the NAR bundles.
    mvn \
        clean package \
        -D nifi.version=${PRODUCT_VERSION} \
        -Dmaven.javadoc.skip=true \
        -Denforcer.skip=true \
        -DincludeProvidedScope=false

    # Ship the SBOM of each NAR instead of the aggregate SBOM of the build. The aggregate SBOM
    # merges the dependency graphs of all Maven modules, including the test-only
    # nifi-iceberg-test-utils module and the standalone resolution of nifi-iceberg-common, so it
    # lists dependency versions that are not shipped in any NAR.
    for NAR in nifi-iceberg-services-api-nar nifi-iceberg-services-nar nifi-iceberg-processors-nar; do
        cp "./${NAR}/target/${NAR}-${NIFI_ICEBERG_BUNDLE_VERSION}.nar" /stackable
        cp "./${NAR}/target/bom.json" "/stackable/${NAR}-${NIFI_ICEBERG_BUNDLE_VERSION}.cdx.json"
    done

    # Save disk space, even for intermediate images
    (cd .. && rm -r ${NIFI_ICEBERG_BUNDLE_VERSION})

# Set correct groups
chmod g=u /stackable/*.nar
chmod g=u /stackable/*.cdx.json
fi
EOF

FROM local-image/java-devel AS opa-authorizer-builder

ARG NIFI_OPA_AUTHORIZER_PLUGIN_VERSION
ARG STACKABLE_USER_UID
ARG PRODUCT_VERSION

USER ${STACKABLE_USER_UID}
WORKDIR /stackable

COPY --chown=${STACKABLE_USER_UID}:0 nifi/opa-plugin/stackable/patches/patchable.toml /stackable/src/nifi/opa-plugin/stackable/patches/patchable.toml
COPY --chown=${STACKABLE_USER_UID}:0 nifi/opa-plugin/stackable/patches/${NIFI_OPA_AUTHORIZER_PLUGIN_VERSION} /stackable/src/nifi/opa-plugin/stackable/patches/${NIFI_OPA_AUTHORIZER_PLUGIN_VERSION}

RUN <<EOF
mkdir -p /stackable

cd "$(/stackable/patchable --images-repo-root=src checkout nifi/opa-plugin ${NIFI_OPA_AUTHORIZER_PLUGIN_VERSION})/authorizer"

# Create snapshot of the source code including custom patches
tar -czf /stackable/nifi-opa-plugin-${NIFI_OPA_AUTHORIZER_PLUGIN_VERSION}-src.tar.gz .

mvn \
    clean package \
    -DskipTests \
    -Dmaven.javadoc.skip=true \
    -Dmaven.site.skip=true \
    -Pnifi-${PRODUCT_VERSION}

cp ./target/opa-authorizer.nar /stackable/opa-authorizer.nar
cp ../LICENSE /stackable/LICENSE

# Set correct permissions
chmod g=u /stackable/opa-authorizer.nar
EOF

FROM local-image/java-base AS final

ARG PRODUCT_VERSION
ARG RELEASE_VERSION
ARG STACKABLE_USER_UID
ARG NIFI_OPA_AUTHORIZER_PLUGIN_VERSION

LABEL name="Apache NiFi" \
    maintainer="info@stackable.tech" \
    vendor="Stackable GmbH" \
    version="${PRODUCT_VERSION}" \
    release="${RELEASE_VERSION}" \
    summary="The Stackable image for Apache NiFi." \
    description="This image is deployed by the Stackable Operator for Apache NiFi."

COPY --chown=${STACKABLE_USER_UID}:0 --from=nifi-builder /stackable/nifi-${PRODUCT_VERSION}-stackable${RELEASE_VERSION} /stackable/nifi-${PRODUCT_VERSION}-stackable${RELEASE_VERSION}/
COPY --chown=${STACKABLE_USER_UID}:0 --from=nifi-builder /stackable/nifi-${PRODUCT_VERSION}-stackable${RELEASE_VERSION}-src.tar.gz /stackable
COPY --chown=${STACKABLE_USER_UID}:0 --from=nifi-builder /stackable/stackable-bcrypt.jar /stackable/stackable-bcrypt.jar
COPY --chown=${STACKABLE_USER_UID}:0 --from=nifi-iceberg-bundle-builder /stackable/*.nar /stackable/nifi-${PRODUCT_VERSION}-stackable${RELEASE_VERSION}/lib/
COPY --chown=${STACKABLE_USER_UID}:0 --from=nifi-iceberg-bundle-builder /stackable/*.cdx.json /stackable/nifi-${PRODUCT_VERSION}-stackable${RELEASE_VERSION}/lib/
COPY --chown=${STACKABLE_USER_UID}:0 --from=nifi-iceberg-bundle-builder /stackable/*-src.tar.gz /stackable
COPY --chown=${STACKABLE_USER_UID}:0 --from=nifi-builder /stackable/git-sync /stackable/git-sync
COPY --chown=${STACKABLE_USER_UID}:0 --from=patched-logback /stackable/*-src.tar.gz /stackable

COPY --chown=${STACKABLE_USER_UID}:0 --from=opa-authorizer-builder /stackable/opa-authorizer.nar /stackable/nifi-${PRODUCT_VERSION}-stackable${RELEASE_VERSION}/lib/nifi-opa-authorizer-nar-${NIFI_OPA_AUTHORIZER_PLUGIN_VERSION}.nar
COPY --chown=${STACKABLE_USER_UID}:0 --from=opa-authorizer-builder /stackable/nifi-opa-plugin-${NIFI_OPA_AUTHORIZER_PLUGIN_VERSION}-src.tar.gz  /stackable
COPY --chown=${STACKABLE_USER_UID}:0 --from=opa-authorizer-builder /stackable/LICENSE /licenses/NIFI_OPA_PLUGIN_LICENSE
COPY --chown=${STACKABLE_USER_UID}:0 nifi/stackable/bin /stackable/bin
COPY --chown=${STACKABLE_USER_UID}:0 nifi/licenses /licenses

RUN <<EOF
microdnf update

# git-core: Required for git-sync. The git package additionally pulls in Perl (via perl-Git),
# which is only needed for git subcommands we don't use, such as git svn and git send-email.
# python-pip: Required to install Python packages, as they might be pulled in by custom Python processors
microdnf install --nodocs \
  git-core \
  python-pip

microdnf clean all
rm -rf /var/cache/yum

# For backwards compatibility we create a softlink in /bin where the jar used to be as long as we are root
# This can be removed once older versions / operators using this are no longer supported
ln -s /stackable/stackable-bcrypt.jar /bin/stackable-bcrypt.jar

ln -s /stackable/nifi-${PRODUCT_VERSION}-stackable${RELEASE_VERSION} /stackable/nifi

# fix missing permissions / ownership
chown --no-dereference ${STACKABLE_USER_UID}:0 /stackable/nifi
chmod --recursive g=u /stackable/bin
chmod g=u /stackable/nifi-${PRODUCT_VERSION}-stackable${RELEASE_VERSION}
chmod g=u /stackable/*-src.tar.gz
EOF

# ----------------------------------------
# Checks
# This section is to run final checks to ensure the created final images
# adhere to several minimal requirements like:
# - check file permissions and ownerships
# ----------------------------------------

# Check that permissions and ownership in /stackable are set correctly
# This will fail and stop the build if any mismatches are found.
RUN <<EOF
/bin/check-permissions-ownership.sh /stackable ${STACKABLE_USER_UID} 0
EOF

# ----------------------------------------
# Attention: Do not perform any file based actions (copying/creating etc.) below this comment because the permissions would not be checked.
# ----------------------------------------

USER ${STACKABLE_USER_UID}

ENV HOME=/stackable
ENV NIFI_HOME=/stackable/nifi
ENV PATH="${PATH}:/stackable/nifi/bin"

WORKDIR /stackable/nifi
CMD ["bin/nifi.sh", "run"]
