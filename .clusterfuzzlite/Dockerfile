# ============================================================
# .clusterfuzzlite/Dockerfile
# Base image for building the fuzz harnesses under ClusterFuzzLite.
# ============================================================

FROM gcr.io/oss-fuzz-base/base-builder@sha256:2f36f13919efcfbb87199a28374b28cd10f070d6a492594ec1a744b637b56657

COPY . $SRC/StackAllocator
COPY .clusterfuzzlite/build.sh $SRC/

WORKDIR $SRC/StackAllocator
