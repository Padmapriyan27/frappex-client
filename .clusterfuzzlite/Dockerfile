# Image for ClusterFuzzLite: OSS-Fuzz's Python builder with Atheris, pinned by
# digest so the build is reproducible.
FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:14e5e4959046013b03dd824d214812310842f5850604970781c59c7bdcb4082a
COPY . $SRC/frappex-client
WORKDIR $SRC/frappex-client
COPY .clusterfuzzlite/build.sh $SRC/
