---
title: "Tactical Speech Enhancement"
description: "Real-time speech denoising on two Raspberry Pi 5 headset units, built during military service at the Army Future Innovation Research Center."
icon: fas fa-headset
tags: ["Speech Enhancement", "Edge AI", "Raspberry Pi"]
link: "https://github.com/sungmin-park-dev/tactical-speech-enhancement"
github_repo: "sungmin-park-dev/tactical-speech-enhancement"
permalink: /projects/tactical-speech-enhancement/
order: 4
status: completed
project_type: software
---

## Overview

Two Raspberry Pi 5 units carry two-way voice over Wi-Fi and remove noise in
real time with the streaming ONNX version of GTCRN. When a large peak or
clipping is detected, the affected segment is muted and the gain comes back
gradually. The public version covers single-microphone headset communication
between two peers and the software validation behind it, with automated tests
in CI.

## Links

- [Repository](https://github.com/sungmin-park-dev/tactical-speech-enhancement)
