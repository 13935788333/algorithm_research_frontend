# 第21组：语音匿名化（韵律克隆 + 流式语音匿名化）

> 本组共提交 **2 个方法**，均在同一个 PR 与本 README 中列出：
> - 方法一：韵律克隆说话人匿名化 —— 方法 ID `group_21_speaker_anon`（线上 `http://1.92.108.183:7860`）
> - 方法二：流式语音匿名化（Stream-Voice-Anon）—— 方法 ID `group_21_stream_voice_anon`（线上 `http://1.92.108.183:8000`）

## 1. 小组与项目

| 信息 | 本组填写 |
| --- | --- |
| 组号 | 第 21 组 |
| 选题名称 | 语音匿名化：①「Prosody Is Not Identity」韵律克隆 ② Stream-Voice-Anon 流式语音匿名化 |
| 成员 | 刘思涵（GitHub：13935788333） |
| 方法一 ID | `group_21_speaker_anon` |
| 方法二 ID | `group_21_stream_voice_anon` |
| 本组仓库与提交分支 | https://github.com/13935788333/algorithm_research_frontend/tree/group_21_submission |

本组围绕「语音隐私保护的主动防御」，复现并工程化了两种互补的说话人匿名化方法：

- **方法一 · 韵律克隆**：Meyer 等人提出的「韵律克隆」方法，在保留语音内容的前提下弱化说话人身份特征，适用于单声道语音素材，目标是在可懂度基本不变的情况下提升原声→匿名的 EER。
- **方法二 · 流式语音匿名化**：基于 Stream-Voice-Anon（Plus v0.2.0），用神经音频编解码器 + 语言模型做流式音色转换，并对说话人嵌入做 alpha 加权随机化，实现可实时、可控强度的匿名化。

## 2. 论文与代码来源

**方法一 · 韵律克隆**
- 论文：Meyer, S. 等. *Prosody Is Not Identity: A Speaker Anonymization Approach Using Prosody Cloning.* ICASSP 2023.
- baseline / 开源项目：`speaker-anonymization`（prosody_cloning 版）公开实现，包含 Voice-Privacy-Challenge-2020 相关代码。
- 本组算法代码与复现工程：https://github.com/13935788333/prosody-cloning-repro

**方法二 · 流式语音匿名化**
- 论文：*Stream-Voice-Anon: Enhancing Utility of Real-Time Speaker Anonymization via Neural Audio Codec and Language Models*（arXiv:2601.13948）。
- 上游项目：StreamVoiceAnon Plus v0.2.0（含 `dual_ar_delay_0_8.pth`、`campplus_cn_common.bin` 等权重）。
- 本组算法代码与复现工程：https://github.com/13935788333/stream-voice-anon

- 第三方许可证与引用：保留上游仓库原有许可证与引用说明；本组仅用于课程复现与平台接入。

## 3. 本组实现内容

**方法一 · 韵律克隆**

| 功能 | 完成状态 | 实现位置与验证方式 |
| --- | --- | --- |
| 复现韵律克隆匿名化全流程（ASR→音素级韵律归一化→说话人嵌入→GAN 匿名嵌入→韵律随机偏移→TTS 重合成） | 已完成 | 源码仓库 `code/` |
| 修复 GAN 输出未反归一化导致的失真 bug（`x = generated × std + mean`） | 已完成 | 源码仓库 `code/patches/fix_denormalization.patch` |
| 五档韵律偏移对比实验（off / none / 95,105 / 90,110 / 80,120） | 已完成 | 源码仓库 `results/csv`、`results/figures` |
| ASV / ASR 评测（EER、PER、WER、F0 相关、cosine 距离） | 已完成 | 源码仓库 `results/csv/*_summary.csv` |
| Gradio 演示服务部署 | 已完成 | 线上服务 http://1.92.108.183:7860 |
| 平台 `/process` HTTP 接口适配 | 已完成（已实测） | 见第 6、8 节接口说明 |

**方法二 · 流式语音匿名化（Stream-Voice-Anon）**

| 功能 | 完成状态 | 实现位置与验证方式 |
| --- | --- | --- |
| 复现流式音色转换 + alpha 加权嵌入随机化匿名化 | 已完成 | `algorithms/group_21_stream_voice_anon/`、源码仓库 |
| alpha 梯度与多参考对比实验（α∈0.8/0.6，多参考 max 融合） | 已完成 | `experiments/`、`figures/` |
| 指标评测（SECS / EER / WER / RTF / delay） | 已完成 | `compute_metrics.py`、`measure_stream.py` |
| FastAPI `/anonymize`（返回二进制 wav）+ `/health` 服务 | 已完成 | 线上服务 http://1.92.108.183:8000 |
| 平台 `/process` JSON 契约适配（`platform_adapter.py`） | 已完成（适配层已就绪） | 见第 6、8 节与算法 README |

## 4. 输入、输出与参数

**方法一 · 韵律克隆**

| 输入字段 | 素材类型与格式 | 必填 | 限制与说明 |
| --- | --- | --- | --- |
| `audio` | 音频（wav / flac / mp3 等） | 是 | 单声道优先，≤50 MB |

| 参数字段 | 类型 | 默认值与范围 | 作用 |
| --- | --- | --- | --- |
| `offset_mode` | select | 默认 `none`；可选 `off` / `none` / `95_105` / `90_110` / `80_120` | 5 档韵律偏移尺度，偏离 100 越多匿名化越强 |

| 输出 | 文件类型 | 含义 |
| --- | --- | --- |
| 匿名化语音 | WAV | 经韵律偏移与重合成后的匿名语音 |

**方法二 · 流式语音匿名化**

| 输入字段 | 素材类型与格式 | 必填 | 限制与说明 |
| --- | --- | --- | --- |
| `src` | 音频（wav / mp3 等） | 是 | 要被匿名化的源音频，≤25 MB |
| `ref` | 音频 | 否 | 参考音色来源；不传则服务端用默认参考 |
| `ref2` / `ref3` | 音频 | 否 | 多参考音色（可选） |

| 参数字段 | 类型 | 默认值与范围 | 作用 |
| --- | --- | --- | --- |
| `alpha` | number | 默认 `0.8`；范围 `0–1`，步长 `0.05` | 匿名化强度，越小越强；1.0 为纯音色转换（无匿名化），0.0 近似随机噪声，明显拐点约 0.7 |
| `delay` | integer | 默认 `2`；范围 `0–8` | 流式延迟（帧）；演示建议 ≥2，`delay=0` 配 `torch.compile` 会触发约 30s 重编译 |

| 输出 | 文件类型 | 含义 |
| --- | --- | --- |
| 匿名化语音 | WAV（44.1kHz / 单声道 / 16-bit） | 向参考音色靠拢、源说话人身份被削弱的匿名语音 |

## 5. 环境与安装

**方法一 · 韵律克隆**
- 操作系统：Linux（Ubuntu 20.04+）/Windows；Python 3.10。
- 依赖：torch 2.4.0+cu124；ESPnet2（Branchformer ASR，音素级）；SpeechBrain（ECAPA-TDNN，ASV）；FastSpeech2 + HiFiGAN；FastAPI + uvicorn。
- 计算：建议 NVIDIA V100/A100 及以上；CPU 亦可运行但较慢。
- 依赖文件与安装脚本见源码仓库的 `reproduce/` 与 `code/` 目录。

安装示例（详见源码仓库）：

```bash
conda create -n anon python=3.10 -y
conda activate anon
pip install torch==2.4.0 --index-url https://download.pytorch.org/whl/cu124
# 其余依赖与模型权重见源码仓库说明
```

**方法二 · 流式语音匿名化**
- 操作系统：Linux（Ubuntu 20.04+）；Python 3.10；CUDA 12.x。
- 依赖：StreamVoiceAnon Plus v0.2.0（神经音频编解码器 + AR 语言模型）、CAMPPlus 说话人嵌入、FastAPI + uvicorn。
- 计算：需 GPU（CUDA）推理；模型权重约 1.45GB，按源码仓库说明从 hf-mirror 下载到 `pretrained_checkpoints/`。
- API/部署额外依赖：`fastapi`、`uvicorn[standard]`、`python-multipart`、`paramiko`（见 `algorithms/group_21_stream_voice_anon/requirements-api.txt`）。

## 6. 启动与运行

**方法一 · 韵律克隆**
1. 算法服务：已部署于 `http://1.92.108.183:7860`，对外提供 `POST /process`（multipart 字段：`audio` 文件、`method_id`、`parameters` JSON 字符串；返回 `artifacts` JSON），已实测通过；根路径 `/` 保留 Gradio 演示界面。服务由 systemd 单元 `speech-anon` 常驻，开机自启。
2. 前端：克隆本组 Fork 后执行 `npm install && npm run dev`，在「方法集合」中找到「说话人匿名化（韵律克隆）」。
3. 第一次运行：使用样例 `1089_original.flac`，参数 `offset_mode=80_120`。
4. 结果：匿名化 WAV 可在页面预览与下载。

算法配置文件：[`public/methods/group_21_speaker_anon.json`](public/methods/group_21_speaker_anon.json)

**方法二 · 流式语音匿名化**
1. 算法服务：已部署于 `http://1.92.108.183:8000`，原生接口 `POST /anonymize`（form：`src`/`ref` 文件 + `alpha`/`delay`）返回二进制 `audio/wav`；`GET /health` 健康检查；`/docs` 为 OpenAPI。服务由 systemd 单元 `sva-api` 常驻。
2. 平台接口：算法服务根目录已附带 `platform_adapter.py`，在 `app.py` 末尾接入后即提供 `POST /process`，返回平台要求的 `{artifacts:[{kind,label,filename,url}]}` JSON。接入片段：
   ```python
   from platform_adapter import register_platform_routes
   register_platform_routes(app, lambda: wrapper, DEFAULT_REF)
   ```
   并设置 `PUBLIC_BASE_URL=http://1.92.108.183:8000`、`PLATFORM_OUT_DIR=platform_outputs` 后重启 `sva-api`。
3. 前端：在「方法集合」中找到「流式语音匿名化（Stream-Voice-Anon）」，上传源音频（可附参考音频），设置 `alpha=0.8`、`delay=2` 后「开始处理」。
4. 结果：返回 JSON 中的匿名化 WAV 链接可在页面预览与下载。

算法配置文件：[`public/methods/group_21_stream_voice_anon.json`](public/methods/group_21_stream_voice_anon.json)

## 7. 样例与实际结果

**方法一 · 韵律克隆**

| 样例 | 输入链接 | 输出链接 | 参数 | 观察重点 |
| --- | --- | --- | --- | --- |
| 1089 说话人匿名化 | [1089_original.flac](public/samples/group_21_speaker_anon/1089_original.flac) | [1089_anon_80-120.wav](public/samples/group_21_speaker_anon/1089_anon_80-120.wav) | offset_mode=80_120 | 说话人身份被弱化，语音内容基本可懂 |

**方法二 · 流式语音匿名化**

| 样例 | 输入链接 | 输出链接 | 参数 | 观察重点 |
| --- | --- | --- | --- | --- |
| 带参考音色的匿名化（azuma_0 源 / trump_0 参考） | [input.wav](public/samples/group_21_stream_voice_anon/input.wav) | [output.wav](public/samples/group_21_stream_voice_anon/output.wav) | alpha=0.8, delay=2 | 音色向参考靠拢，源说话人身份被削弱 |

## 8. 验证与已知限制

**方法一 · 韵律克隆**
- 实际执行过的测试：五档偏移下，原声→匿名的 EER 约 36.7%–43.3%，PER≈3%，Whisper WER≈0%，F0 Pearson 相关 0.83→0.71，cosine 距离≈1.47。
- 接口状态：`/process` 已部署并实测通过（`http://1.92.108.183:7860/process`，HTTP）；公网 HTTPS 页面调用时需 HTTPS 反向代理。
- 已知限制：极端偏移下自然度下降；当前接口为同步返回，暂不支持异步任务轮询；算法运行需算法服务器开机（GPU 常驻服务，重启后约 2–3 分钟完成模型加载）。

**方法二 · 流式语音匿名化**
- 实际执行过的指标：SECS（参考）0.769→0.696、SECS（源）0.426/0.438、多参考 max 0.607→0.425、EER 0.388/0.380、WER 0.106→0.132（基线 0.078）、RTF 0.162（约 8.6× 实时）。
- 接口状态：原生 `/anonymize` 已部署并实测（`http://1.92.108.183:8000`）；平台 `/process` 适配层已就绪，接入 `platform_adapter.py` 并设 `PUBLIC_BASE_URL` 后即可跑通。
- 已知限制：`alpha` 越小匿名越强但自然度与可懂度会下降（拐点约 0.7）；EER 未达随机猜测天花板（n_same=8，仅作趋势参考）；`delay=0` 配 `torch.compile` 首次约 30s 重编译，不建议；`X-API-Key` 仅保护 `/anonymize`，`/process` 由平台网关侧管控。

## 9. 附加文档

- **方法一**
  - [源码与复现工程](https://github.com/13935788333/prosody-cloning-repro)
  - [算法代码与接口说明](algorithms/group_21_speaker_anon/README.md)
  - [方法配置文件](public/methods/group_21_speaker_anon.json)
- **方法二**
  - [源码与复现工程](https://github.com/13935788333/stream-voice-anon)
  - [算法代码与接口说明](algorithms/group_21_stream_voice_anon/README.md)
  - [方法配置文件](public/methods/group_21_stream_voice_anon.json)
