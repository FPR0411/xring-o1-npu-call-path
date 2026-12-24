# XRING O1 XNN Call Path

## Scope

This experiment ran in a standalone, non-root Android test app using locally generated synthetic NBG graphs with fixed shapes and data. No language-model weights, Transformer layers, or GGUF conversions were executed.

Public entry points listed below are symbol names observed in system libraries; internal names come from sampled runtime call stacks. Binary offsets and inferred C declarations are intentionally omitted.

## Observed call flow

```text
Standalone Android test app
  |
  | vendor client helper constructs predictor configuration
  v
libxnn.so: XNNPredictor_create
  |
  | load a locally generated NBG through the predictor memory-model path
  | internal runtime creates a network/model handle
  v
Predictor input/output tensors
  |
  | get tensor address
  | synchronize tensor cache around CPU-visible input/output access
  v
libxnn.so: XNNPredictor_run
  |
  +--> NPURuntime::run
         |
         +--> NPUStream::run
                |
                +--> UMD Stream::LaunchTask
                       |
                       +--> StreamImpl::LaunchTask / Launch
                              |
                              +--> IPCDriver::Send / Receive
  |
  +--> XNNPredictor_synchronize
         |
         +--> NPURuntime::synchronize
                |
                +--> Stream::Synchronize / StreamImpl::Wait
  |
  +--> CPU-side readback and per-element comparison
  |
  +--> XNNPredictor_free
```

The asynchronous path was also observed in samples:

```text
XNNPredictor_asyncRun
  -> NPURuntime::asyncRun
  -> NPUStream::asyncRun
  -> Stream::LaunchTaskAsync
  -> IPCDriver::Send / Receive
  -> XNNPredictor_synchronize
  -> Stream::Synchronize / StreamImpl::Wait
```

Because `simpleperf` samples CPU-side runtime frames and does not expose NPU hardware counters, this diagram describes the observed software call path only—it does not imply utilization across all six NPU cores.

## Evidence and controls

All evidence was collected from a real app process on one Xiaomi 15S Pro (`XRING O1`):

1. **Predictor creation**: The test app loaded system-visible XNN libraries and created a predictor from locally generated synthetic NBG inputs.
2. **Runtime stack sampling**: `simpleperf` captured the run and synchronization paths through `NPURuntime`, NPU stream launch, IPC driver communication, and stream wait.
3. **Poison-buffer control**: Output buffers were pre-filled with poison values; skipping submission left those values untouched.
4. **Numerical verification**: Submitted workloads were synchronized and compared element-by-element against an independent CPU reference, yielding zero maximum absolute error on tested runs.
5. **Resource cleanup**: Releasing the predictor returned the test process's observed device file-descriptor count to its prior baseline.

A return code of `0` from `XNNPredictor_run` is not sufficient proof on its own—it does not confirm completion, output modification, or backend selection. Synchronization, the poison control, numerical checks, and sampled stack frames together form the evidence.

> **Throughput note**: One fixed INT8 synthetic projection batch reported roughly `225.4 jobs/s` across 600 jobs. That figure is specific to that graph, test harness, firmware, and timing boundary. It is not a tokens-per-second metric and cannot be extrapolated to Qwen or other GGUF models.

## Unverified paths and open questions

- **`libxnn_llm.so`**: Exposes LLM-oriented symbols (including a prefill entry point), but its full C ABI and a minimal dense-layer input contract were not established and were not used here.
- **Mapping / compiler route**: Static inspection found a path involving `libxnn_mapping.so`, `OvxlibMapping`, `libovxlib.so`, and OpenVX. It was not executed in this experiment; its input contract, permissions, side effects, and generality remain unverified.
- **Missing public SDK artifacts**: No vendor SDK headers, stable struct definitions, or documented way to disable all fallback behavior were available, so no guessed prototypes are published.
- **Graph generality**: Accepting fixed synthetic NBG graphs does not establish support for arbitrary graphs, quantization schemes, model weights, or GGUF tensors.
- **Runtime integration**: No XNN backend was integrated into `ggml` or `Mobiinfer`, and no language model was executed on the NPU.

## Reproduction boundaries

Reproducing these observations requires a device and software build exposing the same XNN interfaces, a legally obtained matching NBG compiler/runtime toolchain, and a standalone Android test harness. NBG artifacts and vendor libraries are intentionally omitted here. Avoid inferring struct layouts from reverse-engineered offsets or calling undocumented functions with guessed arguments.

## References

- [Android simpleperf documentation](https://developer.android.com/tools/simpleperf)
