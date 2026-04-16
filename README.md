# Qwen3-VL-Local-Deployment
Local deployment and performance monitoring of Qwen3-VL-2B model on RTX 4060 GPU with WSL2.
# Qwen3-VL Local Deployment & Monitoring

### 📌 项目简介 (Introduction)
本项目在本地 **WSL2 (Ubuntu 22.04)** 环境下，利用 **NVIDIA RTX 4060 (8GB)** 成功部署了 **Qwen3-VL-2B-Instruct** 多模态大模型。
This project demonstrates the local deployment of the Qwen3-VL-2B model on a consumer-grade GPU.

### 🚀 技术亮点 (Technical Highlights)
- **环境配置 (Environment):** Miniconda + PyTorch + CUDA 12.x.
- **显存优化 (GPU Optimization):** 通过实时监控，实现模型加载后显存占用稳定在 ~5.5GB。
- **算法研究 (Algorithm):** 深入理解 Cross-Entropy Loss 原理，并应用于多模态推理测试。

### 📊 硬核展示 (Proof of Work)
#### 1. 显存监控 (Memory Usage Monitoring)
![NVIDIA-SMI Monitoring](images/屏幕截图%202026-04-16%20165244.png)
> *注：截图展示了模型运行时的实时显存调度，证明了真实的本地算力调控能力。*

#### 2. 运行脚本 (Running Script)
`python chat.py`
