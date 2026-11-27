# Notebook 一键推理脚本合集
本仓库存放 `.ipynb` GPU推理笔记本，适配 Google Colab、Kaggle Notebook 双平台，脚本内置 cloudflared 隧道，输出公网地址，可对接 Cherry Studio 使用。

> ⚠️ 重要区分：脚本后缀都是 `.ipynb`，但环境不互通，**禁止跨平台混用**
> - 前缀 `colab_` → 在 Google Colab 运行
> - 前缀 `kaggle_` → 在 Kaggle Notebook 运行

## 📂 现有脚本
### LLM 推理脚本
- Colab：Ollama + Qwen3.5 / vLLM + Qwen2.5
- Kaggle：llama-cpp 后端 Qwen3.6 / Llama 系列

### 视频生成（MiniMax-H3）
参考图生成对口型音视频，视频音频同步输出，独立部署方案：
- [Colab部署教程](Colab部署教程)
- [Kaggle部署教程](Kaggle部署教程)

## ✨ 通用特性
- 自动部署环境、拉起 cloudflared 公网隧道
- 同时提供网页聊天界面 + OpenAI 兼容 `/v1` API 端点
- 可直接接入 Cherry Studio，密钥填写 `none` 作为占位（无鉴权）

## 📚 文档导航
- [Colab部署教程](Colab部署教程)
- [Kaggle部署教程](Kaggle部署教程)
- [常见问题 FAQ](FAQ)

## 📌 通用规则
1. 两个平台配额相互独立，闲置会话持续消耗算力额度，用完务必手动停止
2. 隧道链接会随会话重启变化，需要在 Cherry Studio 及时更新地址
3. 免费平台存在闲置自动断线机制，属于平台原生限制

## ⚠️ 免责声明
本项目仅用于个人技术学习、研究用途。脚本依托 Google Colab、Kaggle 公共平台算力与 cloudflared 隧道服务，不受本项目控制。使用者需遵守对应平台用户协议、当地网络法规，自行承担使用过程中产生的全部风险。项目作者不保证服务稳定性、可用性，不对任何直接或间接损失承担责任。
