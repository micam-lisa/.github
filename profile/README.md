# micam-lisa

**MiCam Lisa** — an AOSP camera app for Xiaomi 11 Lite 5G NE (`lisa`) on
Android 17, reimplementing the community MiCam port's features with public
CameraX/Camera2 APIs. Every feature is gated on what the device HAL actually
advertises; HAL-private features (SuperEIS, MiVi2 pipeline) get documented
fallbacks, never faked support.

| Repo | Contents |
|---|---|
| [`re-camera-app`](https://github.com/micam-lisa/re-camera-app) | RE of the community A17 MiCam port, feature matrix, EIS/OIS analysis |
| [`camera-ui`](https://github.com/micam-lisa/camera-ui) | The Android app (CameraX UI) |
| [`camera-core`](https://github.com/micam-lisa/camera-core) | Capture pipeline library |
| [`eis-engine`](https://github.com/micam-lisa/eis-engine) | EIS negotiation + gyro software fallback + tests |
| [`camera2x`](https://github.com/micam-lisa/camera2x) | OSS CameraX-style API over direct Camera2 |
| [`micam-native`](https://github.com/micam-lisa/micam-native) | Clean-room native kernels (C++/JNI) |
| [`tools`](https://github.com/micam-lisa/tools) | RE pipelines (jadx/Ghidra in GitHub Actions) |
| [`device-lisa-config`](https://github.com/micam-lisa/device-lisa-config) | `lisa` lens roles, sensor facts, defaults |
| [`docs`](https://github.com/micam-lisa/docs) | Architecture, dependency map, build guide, status |

Start with [`docs`](https://github.com/micam-lisa/docs) (architecture +
dependency map), then
[`re-camera-app/docs/feature-matrix.md`](https://github.com/micam-lisa/re-camera-app/blob/main/docs/feature-matrix.md).
