# 报告 · 2026-12-19

## 今天选了什么

没选外部链接，今天的仓库就是昨天本地 AI 搭建的实录：Ollama 聊天（qwen3:8b + qwen3.5:9b）、Open WebUI 网页界面、ComfyUI 生图（Z-Image-Turbo 量化版）。全部在 RTX 4060 Laptop 8GB + 16GB 内存的笔记本上实际跑通过，不是抄的教程。

## 为什么记这个

搭建过程里踩的坑比教程里写的实在：Ollama 下载被 TUN 的 fake-ip 拦、Docker per-user 安装开不了虚拟化平台、WSL 版本太旧、Open WebUI 上下文要手动设、ComfyUI 模型目录容易放错、seed 填 0 报错。这些都是搜得到但散落在各处的东西，攒一起下次重装直接照着来。

## 来源

- Ollama：https://ollama.com
- Open WebUI：https://github.com/open-webui/open-webui
- ComfyUI：https://github.com/Comfy-Org/ComfyUI
- Z-Image-Turbo 量化模型：https://huggingface.co/Comfy-Org/z_image_turbo

## 一句话点评

本地生图值得装，本地聊天在 16GB 内存上就是个玩具——这是昨天花了一晚上得出的结论。
