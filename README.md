# XRING O1 NPU Call-Path Notes

Non-root research notes on the vendor XNN inference path observed on a Xiaomi 15S Pro (`XRING O1`). This repository documents the high-level runtime call flow and the exact boundaries of the evidence so other developers can review and reproduce the investigation safely.

> **中文简介**：记录在小米 15S Pro（玄戒 O1）普通 Android 应用上下文中观察到的厂商 XNN 推理调用链与证据边界，重点在于帮助复核调用关系，不包含私有 ABI 定义、二进制偏移或厂商文件。

## Scope at a glance

| Item | Details |
| --- | --- |
| Device / SoC | Xiaomi 15S Pro (`XRING O1`) |
| Privilege level | Standard non-root Android app process |
| Workload tested | Fixed, locally generated synthetic NBG graphs (no LLM weights) |
| Verified evidence | Runtime call stack via `simpleperf`, cache sync, poison-buffer control, CPU reference match |
| Not included | Vendor `.so` files, firmware, SDK headers, NBG binaries, C struct layouts, or offsets |

## Key observations

- A standalone test app loaded the system-visible `libxnn.so` and public client library `libSEGModel.so` without root.
- A vendor client constructor initialized predictor configuration with the NPU backend value used by that client. Treat that value as a build-specific observation, not a portable SDK enum.
- `XNNPredictor_create` accepted locally generated, fixed synthetic NBG inputs. Input/output tensors were accessed via the XNN API with cache synchronization, and predictors were released after each run.
- `simpleperf` samples on the CPU side showed execution entering `NPURuntime`, then the NPU stream and UMD launch path, followed by IPC driver send/receive and stream synchronization/wait.
- Outputs from synthetic runs matched an independent CPU reference element-by-element, while a no-submit poison-buffer control remained unchanged. This validates the tested synthetic NPU path only—not a full language model.

See [docs/CALL_PATH.md](docs/CALL_PATH.md) for the call-flow diagram, evidence breakdown, open questions, and reproduction boundaries.

## Safety and disclaimer

This repository contains only original prose and ASCII diagrams—no vendor libraries, firmware, SDK headers, decompiled instructions, generated NBG files, model weights, device serial numbers, or raw device logs. It does not define or infer C struct layouts or function prototypes.

All observations reflect a single tested device and software build and may change after system updates. Library and symbol names are used solely to identify observed interfaces. This is an independent project and is not affiliated with or endorsed by Xiaomi or VeriSilicon.

## License

Original documentation in this repository is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). This license applies only to original documentation here and grants no rights to third-party software, firmware, trademarks, or other materials.
