# INV-002 — Local inference engine comparison

Status: OPEN; blocked on T-003 model identity

Compare llama.cpp, ONNX Runtime, TensorRT-LLM/TensorRT, Candle and other realistic engines only against the actual model architecture once known. Measure Rust integration, Windows/NVIDIA support, text and vision operations, streaming, structured output, tool calling, cancellation, VRAM/context limits, CPU fallback, licensing and redistribution.

A generic model run is an engine experiment. It cannot satisfy designated-model acceptance. The output must be a matrix with reproducible commands, model hashes, backend, hardware, context, memory, latency, correctness and network state.
