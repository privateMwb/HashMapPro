# ============================================================
# .clusterfuzzlite/Dockerfile
# Base image for building the fuzz harnesses under ClusterFuzzLite.
# ============================================================

FROM gcr.io/oss-fuzz-base/base-builder@sha256:25d3245343b692d753ab39593f019901966e06e8069bf7e1a08ca1346f3f2393

COPY . $SRC/HashMapPro
COPY .clusterfuzzlite/build.sh $SRC/

WORKDIR $SRC/HashMapPro
