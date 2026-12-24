# XRING O1 XNN call path

## What was exercised

The experiment used a standalone, non-root Android test application and locally generated synthetic NBG graphs. No language-model weights were loaded. The tested work used fixed shapes and data generated for the experiment. It was not a GGUF conversion and did not run a Transformer layer.

The public entry points below are symbol names observed in the system libraries. The internal names are names visible in the sampled runtime call stacks. This page intentionally omits binary offsets and guessed C declarations.

## Observed flow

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

The asynchronous route was also observed in samples:

    XNNPredictor_asyncRun
      -> NPURuntime::asyncRun
      -> NPUStream::asyncRun
      -> Stream::LaunchTaskAsync
      -> IPCDriver::Send / Receive
      -> XNNPredictor_synchronize
      -> Stream::Synchronize / StreamImpl::Wait

This is a call-path description, not a claim that all six NPU cores were busy at once. simpleperf sampled CPU-side runtime frames. It did not expose NPU hardware counters.

## Evidence and interpretation

The evidence came from a real app process on one Xiaomi 15S Pro with XRING O1:

1. The test app loaded the system-visible XNN libraries and created a predictor for synthetic, locally generated NBG input.
2. simpleperf sampled the run and synchronization paths through NPURuntime, NPU stream launch, IPC driver communication, and stream wait.
3. Output buffers were initialized with poison values. Skipping submission left the poison values unchanged.
4. Submitted synthetic workloads were synchronized and compared element-by-element with a separate CPU reference. The tested runs reported zero maximum absolute error.
5. Releasing the predictor returned the test process's observed device-file-descriptor count to its prior baseline.

One fixed INT8 synthetic projection batch reported about 225.4 jobs per second across 600 jobs. The result is specific to that graph, test harness, firmware, and timing boundary. It is not a model tokens-per-second result and must not be used to predict Qwen or other GGUF performance.

XNNPredictor_run returning zero is insufficient by itself. A return code does not prove the task completed, that output changed, or that the selected backend was the NPU. The synchronization, poison control, numerical comparison, and sampled runtime path are all part of the evidence.

## Separate paths and unresolved pieces

- libxnn_llm.so exposes LLM-oriented symbols, including a prefill entry point. Its complete C ABI and a safe, minimal dense-layer input contract were not established by this experiment. It was not used for the synthetic projection test.
- Static inspection found an internal mapping/compiler route involving libxnn_mapping.so, OvxlibMapping, libovxlib.so, and OpenVX. That route was not executed as part of the test described here. Its input contract, permissions, side effects, and applicability to arbitrary application graphs remain unverified.
- A vendor SDK header set, stable public structure definitions, and an officially supported method to disable all fallback behavior were not available in this investigation. No guessed prototypes are published here.
- The observed NBG path accepts the test's fixed synthetic graphs. It does not establish that arbitrary graphs, quantization schemes, model weights, or GGUF tensors are accepted.
- The experiment did not integrate an XNN backend into ggml or Mobiinfer and did not run any language model on the NPU.

## Reproduction boundaries

Reproduction requires a device and software build that expose the same XNN interfaces, a legally obtained matching NBG compiler/runtime toolchain, and a standalone app test harness. The NBG files and vendor libraries are intentionally not distributed here. Do not infer structure layouts from reverse-engineered offsets or call undocumented functions with guessed arguments.

simpleperf documentation: <https://developer.android.com/tools/simpleperf>
