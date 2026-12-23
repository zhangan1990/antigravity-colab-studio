# 🚀 Antigravity × Google Colab × Google Drive 云算力工作台

将 **Google Antigravity**（手机/电脑联动指挥）、**Google Colab**（A100 / L4 / T4 云端 GPU 算力）与 **Google Drive**（20TB 云 U 盘持久化存储与本地自动回传）打通的一键运行工作流仓库。

---

## ⚡ 一键在 Google Colab 中打开运行

| 序号 | 工作流笔记本 | 用途说明 | 一键启动 |
| :--- | :--- | :--- | :--- |
| **01** | [`01_colab_pipeline_check.ipynb`](./01_colab_pipeline_check.ipynb) | **1 分钟全链路验收测试**：检测 GPU 型号与显存、初始化 Google Drive 目录、测算 FP16 TFLOPS 算力并生成首张验收图片自动同步回本地电脑 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zhangan1990/antigravity-colab-studio/blob/main/01_colab_pipeline_check.ipynb) |
| **02** | [`02_comfyui_drive_studio.ipynb`](./02_comfyui_drive_studio.ipynb) | **ComfyUI 云盘持久化生图 & 生视频工作台**：高速 SSD 运行程序 + 云盘永久保存模型与工作流 + 作品自动回传电脑（内置 `RealVisXL Lightning` 秒出图与 `Wan 2.1` 开源生视频一键下载，支持自定义无审查开源模型直链） | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zhangan1990/antigravity-colab-studio/blob/main/02_comfyui_drive_studio.ipynb) |

---

## 📁 Google Drive「云 U 盘」自动目录结构

首次运行任一笔记本后，你的 Google 云端硬盘会自动建立 `MyDrive/AI_Workspace/` 目录：

```text
MyDrive/AI_Workspace/
├── models/                  # 永久保存各类开源大模型（关机不丢失，下次免重下）
│   ├── checkpoints/         # SDXL / SD1.5 等完整大模型权重
│   ├── diffusion_models/    # Flux / Wan 2.1 等扩散模型权重
│   ├── text_encoders/       # T5 / UMT5 / CLIP 文本编码器
│   ├── vae/                 # VAE 解码器
│   ├── loras/               # 风格与角色 LoRA
│   ├── controlnet/          # ControlNet 控制模型
│   └── upscale_models/      # 高清放大模型
├── workflows/               # 永久保存你在 ComfyUI 网页里保存的工作流 (.json)
├── inputs/                  # 图生图 / 图生视频的输入参考素材（本地拖入云盘即可在云端读取）
└── outputs/                 # 所有生成的图片与视频（通过 Google Drive 桌面版自动同步回本地电脑）
```

---

## 📱 手机远程指挥本地电脑 Antigravity 示例口令

在手机 **Antigravity App** 中将运行设备切换为你配对好的**本地电脑**，可直接发送：

> `/browser 打开 https://colab.research.google.com/github/zhangan1990/antigravity-colab-studio/blob/main/01_colab_pipeline_check.ipynb ，连接 GPU 并点击“全部运行”，跑完后告诉我分配到了什么型号的显卡以及实测算力。`
