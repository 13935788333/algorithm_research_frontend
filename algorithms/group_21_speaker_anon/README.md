# 算法代码与接口说明（group_21_speaker_anon）

本目录仅放平台接入相关的说明与极简适配骨架；完整复现工程与训练/推理代码见：

- 源码与复现工程：https://github.com/13935788333/prosody-cloning-repro

## 1. 源码结构（详见源码仓库）

```text
code/                  复现与推理代码（含 ESPnet2 ASR、ECAPA-TDNN SV、GAN、FastSpeech2/HiFiGAN）
code/patches/          针对上游的修复补丁（含 GAN 反归一化修复）
reproduce/             环境与复现脚本
results/csv            评测结果（EER / PER / WER / F0 / cosine）
results/audio_samples  示例音频
```

## 2. 平台接口契约（/process）

平台会向方法配置中的 `adapter.endpoint` 发送：

- 方法：`POST`，`multipart/form-data`
- 字段：
  - `audio`：素材文件
  - `method_id`：`group_21_speaker_anon`
  - `parameters`：JSON 字符串，例如 `{"offset_low":80,"offset_high":120,"seed":42}`
- 期望返回（HTTP 200）：

```json
{
  "message": "匿名化完成",
  "artifacts": [
    {
      "kind": "audio",
      "label": "匿名化语音",
      "filename": "anonymized.wav",
      "url": "https://your-host/files/anonymized.wav"
    }
  ]
}
```

失败时返回非 2xx 且 `{"error": "可理解的错误说明"}`。接口需允许前端来源跨域（CORS），且结果文件地址可跨域下载。

## 3. 适配骨架（FastAPI 示例，需接入实际模型）

> 说明：当前线上服务为 Gradio（http://1.92.108.183:7860）。若该服务未直接提供上述 `/process` 契约，可用如下骨架在其前端加一层适配（把上传文件转交匿名化模型/推理函数，返回 artifacts）。示例仅示意契约，具体调用需按源码仓库的推理入口填写。

```python
# adapter_example.py  —— 粘贴到算法服务，pip install fastapi uvicorn python-multipart
from fastapi import FastAPI, UploadFile, File, Form
from fastapi.middleware.cors import CORSMiddleware
import json, tempfile, os, shutil

app = FastAPI()
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],          # 生产环境请收窄为平台来源
    allow_methods=["POST", "GET", "OPTIONS"],
    allow_headers=["*"],
)

@app.post("/process")
async def process(audio: UploadFile = File(...),
                  method_id: str = Form(...),
                  parameters: str = Form("{}")):
    params = json.loads(parameters or "{}")
    low = int(params.get("offset_low", 80))
    high = int(params.get("offset_high", 120))
    tmpdir = tempfile.mkdtemp()
    in_path = os.path.join(tmpdir, audio.filename or "input.wav")
    with open(in_path, "wb") as f:
        shutil.copyfileobj(audio.file, f)

    # TODO: 调用本仓库的匿名化推理入口，生成匿名化 wav -> out_path
    out_path = run_anonymization(in_path, low, high)   # 需实现

    # 需把 out_path 暴露为可访问 URL（静态目录 / 反向代理）
    url = "https://your-host/files/" + os.path.basename(out_path)
    return {"message": "匿名化完成",
            "artifacts": [{"kind": "audio", "label": "匿名化语音",
                           "filename": os.path.basename(out_path), "url": url}]}
```

## 4. 运行注意

- 接口为 HTTP，公网 HTTPS 页面调用存在混合内容限制，建议用 HTTPS 反向代理（Nginx/Caddy）。
- 上传文件名仅作元数据，避免拼接执行命令。
- 结果文件需允许跨域下载，且指向真实可读取的地址。
