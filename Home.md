# minimax-h3-kaggle
MiniMax-H3 音视频同步生成｜Kaggle 免费 T4×2 GPU 一键方案

> 本项目基于 MiniMax-H3，在 Kaggle 免费 GPU 上跑图生口播视频，嘴型和音频自动对齐，全程无需付费。

## ✨ 项目亮点
- ✅ 利用 Kaggle 每周 30 小时免费 T4×2 GPU
- ✅ 模型挂载 Dataset，绕过 Notebook 19.5GB 磁盘上限
- ✅ ComfyUI 一键脚本，自动配置环境、开启 Cloudflare 隧道
- ✅ 输出视频+音频一体，人物嘴型对齐参考图人脸
- ✅ 配套预调好的 ComfyUI 工作流，开箱即用

## 📁 资源清单
- 一键运行脚本：`1.Kaggle一键运行.py`
- 参考图生视频工作流：`2.H3工作流_参考图生视频.json`
- 5个模型文件，合计 32.02GB

## 🚀 快速开始
1. 下载模型，上传为 Kaggle Private Dataset
2. 新建 Notebook，选择 T4×2、开启网络并挂载数据集
3. 粘贴一键脚本运行，拿到 ComfyUI 访问链接
4. 导入工作流，上传参考图，填写提示词生成视频

## 📚 文档导航
- [Kaggle部署教程](Kaggle部署教程)
- [常见问题 FAQ](FAQ)

## ⚠️ 免责提示
本教程仅用于技术学习研究。模型商用请自行核对 MiniMax 官方 License，遵守相关平台规则。

