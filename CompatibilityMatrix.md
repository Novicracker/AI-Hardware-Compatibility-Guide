# AI Hardware Compatibility Matrix

| Hardware       | Frameworks       | Works On     | Notes |
|----------------|-----------------|--------------|-------|
| NVIDIA RTX 4090| PyTorch, TF, llama.cpp | Windows/Linux | Best consumer training GPU |
| AMD RX 7900 XTX| PyTorch ROCm, llama.cpp | Linux (ROCm) | Inference strong, training improving |
| Intel Arc A770 | oneAPI, llama.cpp | Windows/Linux | Experimental, better in SYCL |
| Apple M2 Pro   | MLX, PyTorch Metal | macOS | Optimized for macOS ecosystem |
| Google TPU v4  | TensorFlow, JAX | GCP Cloud | Training at scale only |
