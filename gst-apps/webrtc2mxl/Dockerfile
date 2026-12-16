# SPDX-FileCopyrightText: 2025 CBC/Radio-Canada
# SPDX-License-Identifier: Apache-2.0
#
# Multi-stage Dockerfile for the WebRTC-to-MXL Gateway.
# Build context: repository root (two levels above this file's directory).
#
# Stage 1 – Build React + Vite frontend
# Stage 2 – Runtime on Ubuntu 24.04 (GStreamer + MXL libraries)
#
# Uses webrtcbin (gstreamer1.0-plugins-bad) as a WHEP consumer + a Python WHEP
# handshake. There is no Cargo stage — both webrtcbin and the MXL plugin are
# prebuilt, and there are no closed captions.

# ─────────────────────────────────────────────────────────────────────────────
# Stage 1 – Build React + Vite frontend
# ─────────────────────────────────────────────────────────────────────────────
FROM node:18-bullseye-slim AS frontend-builder

WORKDIR /build

COPY gst-apps/webrtc2mxl/frontend/package.json \
     gst-apps/webrtc2mxl/frontend/package-lock.json* \
     ./

RUN npm install --legacy-peer-deps

COPY gst-apps/webrtc2mxl/frontend/ ./

# Copy CBC Radio-Canada logo into the public directory so Vite includes it
COPY gst-apps/logo/rgb_cbc-radio-canada-col-coul.png ./public/cbc-logo.png

RUN npm run build

# ─────────────────────────────────────────────────────────────────────────────
# Stage 2 – Runtime on Ubuntu 24.04 (GLIBC 2.39)
# ─────────────────────────────────────────────────────────────────────────────
FROM ubuntu:24.04

ARG DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
        python3 \
        python3-pip \
        python3-gi \
        python3-gi-cairo \
        gir1.2-gstreamer-1.0 \
        gir1.2-gst-plugins-base-1.0 \
        gir1.2-gst-plugins-bad-1.0 \
        gstreamer1.0-tools \
        gstreamer1.0-plugins-base \
        gstreamer1.0-plugins-good \
        gstreamer1.0-plugins-bad \
        gstreamer1.0-nice \
        curl \
    && rm -rf /var/lib/apt/lists/*

COPY gst-apps/webrtc2mxl/backend/requirements.txt /tmp/requirements.txt
RUN pip3 install --no-cache-dir --break-system-packages -r /tmp/requirements.txt

# ── MXL libraries ─────────────────────────────────────────────────────────────
COPY dmf-mxl/rust/target/release/libgstmxl.so /tmp/gst-plugins/

COPY dmf-mxl/build/Linux-Clang-Release/lib/libmxl.so.1.1 /opt/mxl/lib/libmxl.so.1.1

RUN cd /opt/mxl/lib \
 && ln -sf libmxl.so.1.1        libmxl.so.1 \
 && ln -sf libmxl.so.1          libmxl.so \
 && GST_PLUGIN_DIR="/usr/lib/$(uname -m)-linux-gnu/gstreamer-1.0" \
 && mv /tmp/gst-plugins/*.so "$GST_PLUGIN_DIR"/ && rmdir /tmp/gst-plugins \
 && ldconfig /opt/mxl/lib "$GST_PLUGIN_DIR" \
 # libgstmxl.so dlopen()s libmxl.so from its compile-time build path; satisfy it
 && mkdir -p /workspace/mxl/build/Linux-Clang-Release/lib \
 && ln -sf /opt/mxl/lib/libmxl.so /workspace/mxl/build/Linux-Clang-Release/lib/libmxl.so

# ── Application code ──────────────────────────────────────────────────────────
COPY gst-apps/webrtc2mxl/backend/ /app/backend/
COPY --from=frontend-builder /build/dist /app/frontend/dist

COPY gst-apps/webrtc2mxl/entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

# ── Environment ───────────────────────────────────────────────────────────────
ENV LD_LIBRARY_PATH=/opt/mxl/lib
ENV MXL_DOMAIN=/mxl-domain
ENV MEDIAMTX_WHEP_URL=http://host.docker.internal:8889/webrtc2mxl/whep
ENV MEDIAMTX_WHIP_URL=http://localhost:8889/webrtc2mxl/whip

EXPOSE 9600

ENTRYPOINT ["/entrypoint.sh"]
