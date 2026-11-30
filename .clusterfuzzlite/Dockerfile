# ============================================================
# .clusterfuzzlite/Dockerfile
# Base image for building the fuzz harnesses under ClusterFuzzLite.
# ============================================================

FROM gcr.io/oss-fuzz-base/base-builder@sha256:036f688603a7b11d4128d130af99beb83f492b791ff874d8567982e6e6b01601

COPY . $SRC/StackAllocator
COPY .clusterfuzzlite/build.sh $SRC/

WORKDIR $SRC/StackAllocator
