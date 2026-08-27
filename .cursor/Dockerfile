# Cloud Agent image for the Apportion Android app.
#
# This app targets a 2016-era toolchain (Android Gradle Plugin 2.0.0, Gradle 2.10,
# compileSdkVersion 23, the pre-AndroidX support library). Those tools require:
#   - JDK 8 to run Gradle 2.10 / AGP 2.0.0 (newer JDKs are incompatible)
#   - A modern JDK (17+) purely to run the Android command-line `sdkmanager`
#   - 32-bit (i386) runtime libraries, because build-tools 23.0.2 ships a 32-bit `aapt`
#   - Android platform 23, build-tools 23.0.2, and the legacy support-library m2repository
FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

# System packages + a modern JDK (used only to drive sdkmanager) + 32-bit libs for aapt.
RUN dpkg --add-architecture i386 \
    && apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        git \
        unzip \
        openjdk-21-jdk-headless \
        libc6:i386 \
        libstdc++6:i386 \
        zlib1g:i386 \
        libncurses6:i386 \
    && rm -rf /var/lib/apt/lists/*

# JDK 8 (Temurin) for the Gradle build itself.
RUN mkdir -p /opt/jdk8 \
    && curl -fsSL -o /tmp/jdk8.tar.gz \
        "https://api.adoptium.net/v3/binary/latest/8/ga/linux/x64/jdk/hotspot/normal/eclipse" \
    && tar -xzf /tmp/jdk8.tar.gz -C /opt/jdk8 --strip-components=1 \
    && rm /tmp/jdk8.tar.gz

# Android SDK: command-line tools + the exact packages this project builds against.
ENV ANDROID_SDK_ROOT=/opt/android-sdk \
    ANDROID_HOME=/opt/android-sdk
RUN mkdir -p "${ANDROID_SDK_ROOT}/cmdline-tools" \
    && curl -fsSL -o /tmp/cmdline-tools.zip \
        "https://dl.google.com/android/repository/commandlinetools-linux-11076708_latest.zip" \
    && unzip -q /tmp/cmdline-tools.zip -d "${ANDROID_SDK_ROOT}/cmdline-tools" \
    && mv "${ANDROID_SDK_ROOT}/cmdline-tools/cmdline-tools" "${ANDROID_SDK_ROOT}/cmdline-tools/latest" \
    && rm /tmp/cmdline-tools.zip \
    && yes | "${ANDROID_SDK_ROOT}/cmdline-tools/latest/bin/sdkmanager" --sdk_root="${ANDROID_SDK_ROOT}" --licenses > /dev/null \
    && "${ANDROID_SDK_ROOT}/cmdline-tools/latest/bin/sdkmanager" --sdk_root="${ANDROID_SDK_ROOT}" \
        "platform-tools" \
        "platforms;android-23" \
        "build-tools;23.0.2" \
        "extras;android;m2repository" > /dev/null \
    && chmod -R a+rX "${ANDROID_SDK_ROOT}"

# Default the build toolchain to JDK 8 so Gradle 2.10 / AGP 2.0.0 run correctly.
ENV JAVA_HOME=/opt/jdk8
ENV PATH="${JAVA_HOME}/bin:${ANDROID_SDK_ROOT}/platform-tools:${ANDROID_SDK_ROOT}/cmdline-tools/latest/bin:${PATH}"

USER ubuntu
