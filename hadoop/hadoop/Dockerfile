# syntax=docker/dockerfile:1.16.0@sha256:e2dd261f92e4b763d789984f6eab84be66ab4f5f08052316d8eb8f173593acf7
# check=error=true

FROM local-image/shared/boost AS boost-builder
FROM local-image/java-devel AS hadoop-builder

ARG PRODUCT_VERSION
ARG RELEASE_VERSION
ARG PROTOBUF_VERSION
ARG AWS_JAVA_SDK_BUNDLE_VERSION
ARG AZURE_STORAGE_VERSION
ARG AZURE_KEYVAULT_CORE_VERSION
ARG ANALYTICSACCELERATOR_S3_VERSION
ARG STACKABLE_USER_UID
ARG CDXGEN_SPEC_VERSION

WORKDIR /stackable

COPY --chown=${STACKABLE_USER_UID}:0 shared/protobuf/stackable/patches/patchable.toml /stackable/src/shared/protobuf/stackable/patches/patchable.toml
COPY --chown=${STACKABLE_USER_UID}:0 shared/protobuf/stackable/patches/${PROTOBUF_VERSION} /stackable/src/shared/protobuf/stackable/patches/${PROTOBUF_VERSION}

RUN <<EOF
microdnf update
# libstdc++ is a runtime dependency for boost,
# automake and libtool are needed to build protobuf,
# python3 runs shared/sbom/vendored_js.py, see the invocation further down
microdnf install libstdc++ automake libtool python3
microdnf clean all
rm -rf /var/cache/yum
mkdir /opt/protobuf
chown ${STACKABLE_USER_UID}:0 /opt/protobuf
EOF

COPY --chown=${STACKABLE_USER_UID}:0 --from=boost-builder /stackable/boost /stackable/boost

ENV BOOST_ROOT=/stackable/boost
ENV LD_LIBRARY_PATH=/stackable/boost/lib
ENV CPATH=/stackable/boost/include

USER ${STACKABLE_USER_UID}
# This Protobuf version is the exact version as used in the Hadoop Dockerfile
# See https://github.com/apache/hadoop/blob/trunk/dev-support/docker/pkg-resolver/install-protobuf.sh
# (this was hardcoded in the Dockerfile in earlier versions of Hadoop, make sure to look at the exact version in Github)
RUN <<EOF
    cd "$(/stackable/patchable --images-repo-root=src checkout shared/protobuf ${PROTOBUF_VERSION})"

    # Create snapshot of the source code including custom patches
    tar -czf /stackable/protobuf-${PROTOBUF_VERSION}-src.tar.gz .

    if [ "$PROTOBUF_VERSION" == "3.7.1" ] || [ "$PROTOBUF_VERSION" == "3.21.12" ]; then
        ./autogen.sh
        ./configure --prefix=/opt/protobuf
        make "-j$(nproc)"
        make install
    else
        # protobuf > 3.21 bundles abseil-cpp and utf8_range as git submodules
        git submodule update --init --recursive
        cmake -S . -B build -DCMAKE_POSITION_INDEPENDENT_CODE=ON -Dprotobuf_BUILD_TESTS=OFF
        cmake --build build --parallel "$(nproc)"
        cmake --install build --prefix /opt/protobuf
    fi
    (cd .. && rm -r ${PROTOBUF_VERSION})
EOF

ENV PROTOBUF_HOME=/opt/protobuf
ENV PATH="${PATH}:/opt/protobuf/bin"

WORKDIR /build
COPY --chown=${STACKABLE_USER_UID}:0 hadoop/hadoop/stackable/patches/patchable.toml /build/src/hadoop/hadoop/stackable/patches/patchable.toml
COPY --chown=${STACKABLE_USER_UID}:0 hadoop/hadoop/stackable/patches/${PRODUCT_VERSION} /build/src/hadoop/hadoop/stackable/patches/${PRODUCT_VERSION}
COPY --chown=${STACKABLE_USER_UID}:0 hadoop/hadoop/stackable/fuse_dfs_wrapper /build
COPY --chown=${STACKABLE_USER_UID}:0 shared/sbom/vendored_js.py /build/vendored_js.py
COPY --chown=${STACKABLE_USER_UID}:0 hadoop/hadoop/stackable/vendored-js/${PRODUCT_VERSION}.json /build/vendored-js.json
USER ${STACKABLE_USER_UID}
# Hadoop Pipes requires libtirpc to build, whose headers are not packaged in RedHat UBI, so skip building this module
# Build from source to enable FUSE module, and to apply custom patches.
# Also skip building the yarn, mapreduce and minicluster modules: this will result in the modules being excluded but not all
# jar files will be stripped if they are needed elsewhere e.g. share/hadoop/yarn will not be part of the build, but yarn jars
# will still exist in share/hadoop/tools as they would be needed by the resource estimator tool. Such jars are removed in a later step.
RUN <<EOF
cd "$(/stackable/patchable --images-repo-root=src checkout hadoop/hadoop ${PRODUCT_VERSION})"

ORIGINAL_VERSION=$(mvn "org.apache.maven.plugins:maven-help-plugin:${HELP_MAVEN_PLUGIN_VERSION}:evaluate" -Dexpression=project.version -q -DforceStdout)
NEW_VERSION=${PRODUCT_VERSION}-stackable${RELEASE_VERSION}

mvn "org.codehaus.mojo:versions-maven-plugin:${VERSIONS_MAVEN_PLUGIN_VERSION}:set" -DnewVersion=${NEW_VERSION}

# Since we skip building the hadoop-pipes module, we need to set the version to the original version so it can be pulled from Maven Central
sed -e '/<artifactId>hadoop-pipes<\/artifactId>/,/<\/dependency>/ { s/<version>.*<\/version>/<version>'"$ORIGINAL_VERSION"'<\/version>/ }' -i hadoop-tools/hadoop-tools-dist/pom.xml

# Create snapshot of the source code including custom patches
tar -czf /stackable/hadoop-${NEW_VERSION}-src.tar.gz .

# We do not pass require.snappy because that is only built in to the MapReduce client and we don't need that
#
# Passing require.openssl SHOULD make the build fail if OpenSSL is not present.
# This does not work properly however because this builder image contains the openssl-devel package which creates a symlink from /usr/lib64/libcrypto.so to the real version.
# Therefore, this build does work but the final image does NOT contain the openssl-devel package which is why it fails there which is why we have to create the symlink over there manually.
# We still leave this flag in to automatically fail should anything with the packages or symlinks ever fail.
mvn \
    clean package install \
    -Pdist,native \
    -pl '!hadoop-tools/hadoop-pipes' \
    -Dhadoop.version=${NEW_VERSION} \
    -Drequire.fuse=true \
    -Drequire.openssl=true \
    -DskipTests \
    -Dmaven.javadoc.skip=true

mkdir -p /stackable/patched-libs/maven/org/apache
cp -r /stackable/.m2/repository/org/apache/hadoop /stackable/patched-libs/maven/org/apache

rm -rf hadoop-dist/target/hadoop-${NEW_VERSION}/share/hadoop/yarn
rm -rf hadoop-dist/target/hadoop-${NEW_VERSION}/share/hadoop/mapreduce
rm hadoop-dist/target/hadoop-${NEW_VERSION}/share/hadoop/client/hadoop-client-minicluster-*.jar
rm hadoop-dist/target/hadoop-${NEW_VERSION}/share/hadoop/tools/lib/hadoop-minicluster-*.jar

cp -r hadoop-dist/target/hadoop-${NEW_VERSION} /stackable/hadoop-${NEW_VERSION}
sed -i "s/${NEW_VERSION}/${ORIGINAL_VERSION}/g" hadoop-dist/target/bom.json
mv hadoop-dist/target/bom.json /stackable/hadoop-${NEW_VERSION}/hadoop-${NEW_VERSION}.cdx.json

# Create the SBOM of the third-party JavaScript that is checked into the source tree, mostly
# for the HDFS web UI. These are pre-built files without any package manifest, so no SBOM
# generator can discover them and they are instead recorded in vendored-js.json. That manifest
# pins the SHA-256 of every file it describes, so this fails the build if a Hadoop upgrade
# changed any of them and the recorded versions have to be revisited.
python3 /build/vendored_js.py bom \
  /build/vendored-js.json \
  . \
  "/stackable/hadoop-${NEW_VERSION}/hadoop-webapps-${NEW_VERSION}.cdx.json" \
  "${ORIGINAL_VERSION}" \
  "${CDXGEN_SPEC_VERSION}"

# HDFS fuse-dfs is not part of the regular dist output, so we need to copy it in ourselves
cp hadoop-hdfs-project/hadoop-hdfs-native-client/target/main/native/fuse-dfs/fuse_dfs /stackable/hadoop-${NEW_VERSION}/bin

# Remove source code
(cd .. && rm -r ${PRODUCT_VERSION})

ln -s /stackable/hadoop-${NEW_VERSION} /stackable/hadoop

mv /build/fuse_dfs_wrapper /stackable/hadoop/bin

# Remove unneeded binaries:
#  - code sources
#  - mapreduce/yarn binaries that were built as cross-project dependencies
#  - minicluster (only used for testing) and test .jars
#  - json-io: this is a transitive dependency pulled in by cedarsoft/java-utils/json-io and is excluded in 3.4.0. See CVE-2023-34610.
#  - jdiff: API compatibility reports from the documentation build
#  - static libraries: only needed to link programs against the native libraries, the JVM loads the shared ones
rm -rf /stackable/hadoop/share/hadoop/common/sources/
rm -rf /stackable/hadoop/share/hadoop/hdfs/sources/
rm -rf /stackable/hadoop/share/hadoop/tools/sources/
rm -rf /stackable/hadoop/share/hadoop/common/jdiff/
rm -rf /stackable/hadoop/share/hadoop/hdfs/jdiff/
rm -f /stackable/hadoop/lib/native/*.a
rm -rf /stackable/hadoop/share/hadoop/tools/lib/json-io-*.jar
rm -rf /stackable/hadoop/share/hadoop/tools/lib/hadoop-mapreduce-client-*.jar
rm -rf /stackable/hadoop/share/hadoop/tools/lib/hadoop-yarn-server*.jar
# /stackable/hadoop is a symlink. find doesn't descend into a symlink given as the start path,
# so the trailing slash is required.
find /stackable/hadoop/ -name 'hadoop-minicluster-*.jar' -type f -delete
find /stackable/hadoop/ -name 'hadoop-client-minicluster-*.jar' -type f -delete
find /stackable/hadoop/ -name 'hadoop-*tests.jar' -type f -delete

# Remove tools we don't support, together with the dependencies only they pull in. These jars aren't
# on any classpath by default, but vulnerability scanners still report them.
#  - hadoop-kafka only provides KafkaSink, a metrics2 sink that publishes the daemons' own metrics to a
#    Kafka topic. The operators expose metrics through the Prometheus sink in hadoop-common instead.
#    kafka-clients, lz4-java and zstd-jni are only there because of hadoop-kafka.
#  - sls, gridmix, rumen, dynamometer and resourceestimator need YARN or MapReduce, which we don't
#    ship. junit and hamcrest-core come from hadoop-dynamometer-infra, ojalgo from resourceestimator.
rm -rf /stackable/hadoop/share/hadoop/tools/dynamometer
rm -rf /stackable/hadoop/share/hadoop/tools/resourceestimator
rm -rf /stackable/hadoop/share/hadoop/tools/sls
rm -f /stackable/hadoop/libexec/shellprofile.d/hadoop-gridmix.sh
rm -f /stackable/hadoop/libexec/shellprofile.d/hadoop-kafka.sh
rm -f /stackable/hadoop/libexec/shellprofile.d/hadoop-rumen.sh
for jar in hadoop-kafka kafka-clients lz4-java zstd-jni \
    hadoop-sls hadoop-gridmix hadoop-rumen hadoop-dynamometer-blockgen hadoop-dynamometer-infra \
    hadoop-dynamometer-workload hadoop-resourceestimator ojalgo junit hamcrest-core; do
  rm -f /stackable/hadoop/share/hadoop/tools/lib/${jar}-[0-9]*.jar
done
rm -rf /stackable/.m2

# Set correct groups; make sure only required artifacts for the final image are located in /stackable
chmod -R g=u /stackable
EOF

RUN <<EOF
NEW_VERSION=${PRODUCT_VERSION}-stackable${RELEASE_VERSION}

# Place cloud libraries (for s3a:// and abfs://) in the /stackable/hadoop-cloud-libraries/ folder to
# have one central place for dependant images to pull them from
mkdir -p /stackable/hadoop-cloud-libraries/

# N.B. Version 3.3.6 is not part of SDP as of 25.7.0, but is still required for Hive.
if [[ "$PRODUCT_VERSION" == "3.3.6" ]]; then
    cp /stackable/hadoop/share/hadoop/tools/lib/hadoop-aws-${NEW_VERSION}.jar /stackable/hadoop-cloud-libraries/
    # For some reason it was renamed from "aws-java-sdk-bundle" to "bundle"
    cp /stackable/hadoop/share/hadoop/tools/lib/aws-java-sdk-bundle-${AWS_JAVA_SDK_BUNDLE_VERSION}.jar /stackable/hadoop-cloud-libraries/aws-java-sdk-bundle-${AWS_JAVA_SDK_BUNDLE_VERSION}.jar
    cp /stackable/hadoop/share/hadoop/tools/lib/hadoop-azure-${NEW_VERSION}.jar /stackable/hadoop-cloud-libraries/
    cp /stackable/hadoop/share/hadoop/tools/lib/azure-storage-${AZURE_STORAGE_VERSION}.jar /stackable/hadoop-cloud-libraries/
    cp /stackable/hadoop/share/hadoop/tools/lib/azure-keyvault-core-${AZURE_KEYVAULT_CORE_VERSION}.jar /stackable/hadoop-cloud-libraries/
else
    cp /stackable/hadoop/share/hadoop/common/lib/hadoop-aws-${NEW_VERSION}.jar /stackable/hadoop-cloud-libraries/
    # Starting with Hadoop 3.4.3 the aws-java-sdk-bundle is not included any more.
    curl -o /stackable/hadoop-cloud-libraries/aws-java-sdk-bundle-${AWS_JAVA_SDK_BUNDLE_VERSION}.jar --fail "https://repo.stackable.tech/repository/packages/aws/aws-java-sdk-bundle-${AWS_JAVA_SDK_BUNDLE_VERSION}.jar"
    # Starting with Hadoop 3.4.3 the S3A InputStreamType factory references analyticsaccelerator-s3 (software.amazon.s3.analyticsaccelerator.request.ObjectClient) during S3AFileSystem.initialize.
    curl -o /stackable/hadoop-cloud-libraries/analyticsaccelerator-s3-${ANALYTICSACCELERATOR_S3_VERSION}.jar --fail "https://repo.stackable.tech/repository/packages/aws/analyticsaccelerator-s3-${ANALYTICSACCELERATOR_S3_VERSION}.jar"
    cp /stackable/hadoop/share/hadoop/common/lib/hadoop-azure-${NEW_VERSION}.jar /stackable/hadoop-cloud-libraries/
    cp /stackable/hadoop/share/hadoop/common/lib/azure-storage-${AZURE_STORAGE_VERSION}.jar /stackable/hadoop-cloud-libraries/
    cp /stackable/hadoop/share/hadoop/common/lib/azure-keyvault-core-${AZURE_KEYVAULT_CORE_VERSION}.jar /stackable/hadoop-cloud-libraries/
fi
EOF
