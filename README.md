# XRING O1 NPU call-path notes

Original, non-root research notes on the vendor XNN inference path observed on a Xiaomi 15S Pro with an XRING O1. The goal is to document the high-level call relationship and the limits of the evidence so other developers can reproduce the investigation safely.

本仓库记录在小米 15S Pro（玄戒 O1）普通 Android 应用上下文中观察到的厂商 XNN 推理调用关系，以及证据边界。内容由本项目作者重新撰写，重点是帮助复核调用链，不提供可直接调用的私有 ABI。

## Verified at a high level

- A test application loaded the system-visible libxnn.so and the public client library libSEGModel.so without root.
- A vendor client constructor initialized a predictor configuration with the backend value used by that client for NPU. This value is an observation about that build, not a portable SDK enum.
- XNNPredictor_create accepted locally generated, fixed synthetic NBG files. Predictor input/output tensors were accessed through the XNN API, cache synchronization was performed, and the predictor was released after each test.
- On-device simpleperf samples showed the XNN call entering NPURuntime, then the NPU stream and UMD launch path, followed by IPC driver send/receive and stream synchronization/wait.
- Synthetic outputs were checked against an independent CPU reference. A no-submit poison-buffer control was unchanged. This provides evidence for the tested synthetic NPU path, not for a complete language model.

详细关系、测试范围和限制见 [CALL_PATH.md](docs/CALL_PATH.md)。

## Safety and scope

This repository contains only original prose and an ASCII call-flow diagram. It contains no vendor libraries, firmware, SDK headers, decompiled instruction excerpts, generated NBG files, model weights, device serial numbers, or raw device logs. It does not define or guess C structure layouts or function prototypes.

The documented observations apply to one tested device/software build. They may change with a system update. Library and symbol names are included only to identify the observed interfaces. This project is independent and is not endorsed by Xiaomi or VeriSilicon.

## License

The original documentation in this repository is licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). This grant covers only original documentation here. It does not grant rights to third-party software, firmware, trademarks, or other materials.
