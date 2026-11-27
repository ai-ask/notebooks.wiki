
# minimax-h3-kaggle
MiniMax-H3 视频+音频生成 · Kaggle 免费 GPU 一键包

## 包里有什么
1. `1.Kaggle一键运行.py`             整个粘进一个 Cell 就能跑
2. `2.H3工作流_参考图生视频.json`    跑完后在 ComfyUI 里导入
3. `使用说明.md`                     完整步骤 + 常见问题

## 最重要的一步：改脚本里的 Dataset 路径
打开 `1.Kaggle一键运行.py`，第 7 行：
```python
DATA = Path('/kaggle/input/datasets/casper62985/minimaxh3')
```
把 `casper62985 / minimaxh3` 换成你自己的。格式：
```
/kaggle/input/datasets/你的用户名/你的数据集名
```
填错了也能跑 —— 脚本下面会自动在 `/kaggle/input` 里扫描兜底，
但第一次跑建议直接填对，省得等它扫描。

## 三步跑起来
### 第 1 步：把 5 个模型传成 Kaggle Dataset
Kaggle → Datasets → + New Dataset
名字建议 `minimaxh3`，可见性选 **Private**
上传完点 `New Version`，勾选 `Make dataset available`

需要的 5 个文件（合计 32.02 GB）：
- MiniMax-H3-Ref2VA-Pruned-Q4_K_M.gguf                     11.56 GB
- Qwen3-VL-32B-Instruct-MiniMax-H3-L0-49-IQ4_XS.gguf      13.44 GB
- Qwen3-VL-32B-Instruct-MiniMax-H3-L0-49-mmproj-BF16.gguf   1.20 GB
- minimax_h3_video_vae_fp16.safetensors                     5.21 GB
- minimax_h3_audio_vae_fp32.safetensors                   605.25 MB

下载地址（实测可访问 HTTP 200）：
- [https://huggingface.co/Abiray/MiniMax-H3-Pruned-GGUF/resolve/main/MiniMax-H3-Ref2VA-Pruned-Q4_K_M.gguf](https://huggingface.co/Abiray/MiniMax-H3-Pruned-GGUF/resolve/main/MiniMax-H3-Ref2VA-Pruned-Q4_K_M.gguf)
- [https://huggingface.co/nif0/Qwen3-VL-32B-Instruct-MiniMax-H3-GGUF/resolve/main/Qwen3-VL-32B-Instruct-MiniMax-H3-L0-49-IQ4_XS.gguf](https://huggingface.co/nif0/Qwen3-VL-32B-Instruct-MiniMax-H3-GGUF/resolve/main/Qwen3-VL-32B-Instruct-MiniMax-H3-L0-49-IQ4_XS.gguf)
- [https://huggingface.co/nif0/Qwen3-VL-32B-Instruct-MiniMax-H3-GGUF/resolve/main/Qwen3-VL-32B-Instruct-MiniMax-H3-L0-49-mmproj-BF16.gguf](https://huggingface.co/nif0/Qwen3-VL-32B-Instruct-MiniMax-H3-GGUF/resolve/main/Qwen3-VL-32B-Instruct-MiniMax-H3-L0-49-mmproj-BF16.gguf)
- [https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_fp16.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_fp16.safetensors)
- [https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_audio_vae_fp32.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_audio_vae_fp32.safetensors)

> ⚠️ 文件名必须完全一致，大小写敏感。

### 第 2 步：New Notebook，挂载 Dataset，开启 GPU
- Settings → Accelerator → GPU T4×2
- Settings → Internet → On
- Add Input → 选择你刚上传的 Dataset

### 第 3 步：粘贴脚本并运行
把 `1.Kaggle一键运行.py` 全部粘贴到一个 Cell 中，点击 Run All
等待 5–10 分钟，输出会打印 `trycloudflare.com` 隧道链接。

### 第 4 步：打开 ComfyUI 生成视频
浏览器打开隧道链接
1. Load Workflow → 导入 `2.H3工作流_参考图生视频.json`
2. 在 LoadImage 节点上传参考图（优先正脸清晰照片）
3. 修改提示词 prompt → Queue Prompt
4. 成品视频输出目录：`ComfyUI/output/`

## 为什么要传 Dataset
Kaggle Notebook 本地磁盘只有 19.5 GB，整套模型合计 32.02 GB，放不下。
模型放到 Dataset 挂载在 `/kaggle/input`，脚本使用软链接引用，**不占用 Notebook 本地磁盘空间**。

## 工作流默认参数
- 分辨率：512 × 288
- 帧数：73
- 采样步数：12
- 输出文件：`H3_口播_第一段.mp4`（视频+音频同步生成）

建议先用默认参数跑通一次，确认环境正常后再调整。
参考图决定人物五官、发型、服装、背景、机位，正脸越清晰效果越稳定。

## 常见问题
**Q：提示找不到 Dataset？**
A：在 Add Input 里挂载数据集，或者直接修改脚本第7行路径。

**Q：手机上可以跑吗？**
A：不行，Kaggle Notebook 需要电脑操作。

**Q：免费 GPU 额度够用吗？**
A：每周 30 小时免费 GPU。
⚠️ 免费额度同一时间只能运行一个 Notebook；如果你同时开了 FLUX 生图的 Notebook，二者会抢占资源，需要先关闭其中一个。

**Q：脚本为什么要固定 ComfyUI commit？**
A：H3 的自定义节点依赖特定版本，ComfyUI 自动升级后容易报错。脚本已经锁定版本，无需手动处理。

**Q：模型可以商用吗？**
A：商用请自行查阅 MiniMax 官方 License 协议，以官方最新说明为准。

## 补充说明
- 全程免费：每周 30h 免费 GPU、Private Dataset 存储免费
- 脚本保留 Kaggle 自带 CUDA PyTorch，不重装，规避版本冲突
- 生成速度受分辨率、帧数影响，T4×2 跑 512×288 73帧，一般几分钟出片
```

直接全选复制，保存为 `使用说明.md`。
需要我再输出一份配套的 `使用说明.txt` 纯文本版本吗？