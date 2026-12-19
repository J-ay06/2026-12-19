# 2026-12-19 · 本地 AI 三件套搭建实录

今天不找链接了，记一下昨天在自己笔记本上把本地 AI 跑通的全过程。配置先放这：RTX 4060 Laptop 8GB 显存 + 16GB 内存，就这配置，能跑什么、不能跑什么都试了一遍。

## 装了什么

**聊天：Ollama + Open WebUI**
- Ollama 里下了两个模型：`qwen3:8b` 和 `qwen3.5:9b`，都在 https://ollama.com 直接 pull
- 网页界面用的 Open WebUI（https://github.com/open-webui/open-webui），Docker 跑的，浏览器开 `localhost:3000` 就能聊
- 日常建议关思考模式（消息末尾加 ` /no_think`，或模型参数里 think 设 false），9b 开着思考在 4060 上慢得难受
- 上下文 num_ctx 设 16384 就够了，设太大 16GB 内存直接爆

**生图：ComfyUI + Z-Image-Turbo**
- ComfyUI Desktop 装 E 盘，模板选 Z-Image-Turbo 文生图
- 8GB 显存别下默认的 bf16 全套（20GB+），用量化三件套：主模型 int8、文本编码器 fp8、VAE ae.safetensors，HuggingFace 上 Comfy-Org 的 z_image_turbo 仓库里都有
- 模型放 `ComfyUI-Shared\models\` 下面对应子文件夹（diffusion_models / text_encoders / vae），放错目录模板里选不到
- seed 必须是正整数，填 0 直接报错
- 1024×1024 大概 25 秒一张，中文提示词直接写就行，中文文字渲染也不错
- 另外还试了 SDXL 的写实和动漫 checkpoint，8GB 显存跑 1024 没问题，CFG 4-6、25-30 步

## 踩的坑

1. **Ollama 下载卡在 97%**：开着代理 TUN 模式时，fake-ip 被 Ollama 判定成非公网地址，下载直接被拒。关 TUN、只用系统代理就好了。
2. **Docker 装不上**：per-user 安装没权限开 Virtual Machine Platform，得选 All-users 安装；装完还提示 WSL 太旧，`wsl --update` 一下再重试。
3. **Open WebUI 上下文报错**：模型高级参数里把 num_ctx 设到 16384 解决。
4. 出图前先 `ollama stop` 把聊天模型占的显存释放了，不然容易爆显存。

## 实际感受

说实话，本地聊天模型对我有点鸡肋。9b 关了思考速度还行，但写长文、写编程报告都靠不住，输出长了还会截断。下载量再大也改变不了 16GB 内存只能跑这个级别的事实，它就是个离线兜底 + 不占云端额度的玩具。

生图那套是真有用。本地跑、无审查、断网可用，这个云端给不了。等以后内存升级到 32GB，再考虑本地大模型吧。
