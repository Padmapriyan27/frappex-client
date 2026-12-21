# Image for ClusterFuzzLite: OSS-Fuzz's Python builder with Atheris, pinned by
# digest so the build is reproducible.
FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:4b1ece46fb65c8cf16b8bcb5231bdc7b07f81f842efe9cc3fa9f451501b8e5d6
COPY . $SRC/frappex-client
WORKDIR $SRC/frappex-client
COPY .clusterfuzzlite/build.sh $SRC/
