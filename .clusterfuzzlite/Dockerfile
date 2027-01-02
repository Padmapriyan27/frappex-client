# Image for ClusterFuzzLite: OSS-Fuzz's Python builder with Atheris, pinned by
# digest so the build is reproducible.
FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:f0a6fbb1425d5b59cbcbb8ac3e0413e072d6a6a320bd81c5233fd2c79287aa8b
COPY . $SRC/frappex-client
WORKDIR $SRC/frappex-client
COPY .clusterfuzzlite/build.sh $SRC/
