# 第21组：Prosody Is Not Identity: A Speaker Anonymization Approach Using Prosody Cloning

## 1. 小组与项目

| 信息 | 本组填写 |
| --- | --- |
| 组号 | 第 21 组 |
| 选题名称 | Prosody Is Not Identity: A Speaker Anonymization Approach Using Prosody Cloning |
| 成员 | 刘思涵（GitHub：13935788333） |
| 方法 ID | `group_21_speaker_anon` |
| 本组仓库与提交分支 | https://github.com/13935788333/algorithm_research_frontend/tree/group_21_submission |

本组复现并工程化 Meyer 等人提出的「韵律克隆」说话人匿名化方法：在保留语音内容的前提下弱化说话人身份特征，用于语音隐私保护的主动防御。适用于单声道语音素材，目标是在可懂度基本不变的情况下降低说话人可识别性（提升原声→匿名的 EER）。

## 2. 论文与代码来源

- 论文：Meyer, S. 等. *Prosody Is Not Identity: A Speaker Anonymization Approach Using Prosody Cloning.* ICASSP 2023.
- baseline / 开源项目：`speaker-anonymization`（prosody_cloning 版）公开实现，包含 Voice-Privacy-Challenge-2020 相关代码。
- 本组算法代码与复现工程：https://github.com/13935788333/prosody-cloning-repro
- 第三方许可证与引用：保留上游仓库原有许可证与引用说明；本组仅用于课程复现与平台接入。

## 3. 本组实现内容

| 功能 | 完成状态 | 实现位置与验证方式 |
| --- | --- | --- |
| 复现韵律克隆匿名化全流程（ASR→音素级韵律归一化→说话人嵌入→GAN 匿名嵌入→韵律随机偏移→TTS 重合成） | 已完成 | 源码仓库 `code/` |
| 修复 GAN 输出未反归一化导致的失真 bug（`x = generated × std + mean`） | 已完成 | 源码仓库 `code/patches/fix_denormalization.patch` |
| 五档韵律偏移对比实验（off / none / 95,105 / 90,110 / 80,120） | 已完成 | 源码仓库 `results/csv`、`results/figures` |
| ASV / ASR 评测（EER、PER、WER、F0 相关、cosine 距离） | 已完成 | 源码仓库 `results/csv/*_summary.csv` |
| Gradio 演示服务部署 | 已完成 | 线上服务 http://1.92.108.183:7860 |
| 平台 `/process` HTTP 接口适配 | 已完成（已实测） | 见第 6、8 节接口说明 |

## 4. 输入、输出与参数

| 输入字段 | 素材类型与格式 | 必填 | 限制与说明 |
| --- | --- | --- | --- |
| `audio` | 音频（wav / flac / mp3 等） | 是 | 单声道优先，≤50 MB |

| 参数字段 | 类型 | 默认值与范围 | 作用 |
| --- | --- | --- | --- |
| `offset_mode` | select | 默认 `none`；可选 `off` / `none` / `95_105` / `90_110` / `80_120` | 5 档韵律偏移尺度，偏离 100 越多匿名化越强 |

| 输出 | 文件类型 | 含义 |
| --- | --- | --- |
| 匿名化语音 | WAV | 经韵律偏移与重合成后的匿名语音 |

## 5. 环境与安装

- 操作系统：Linux（Ubuntu 20.04+）/Windows；Python 3.10。
- 依赖：torch 2.4.0+cu124；ESPnet2（Branchformer ASR，音素级）；SpeechBrain（ECAPA-TDNN，ASV）；FastSpeech2 + HiFiGAN；FastAPI + uvicorn（平台接口适配）。
- 计算：建议 NVIDIA V100/A100 及以上；CPU 亦可运行但较慢。
- 依赖文件与安装脚本见源码仓库的 `reproduce/` 与 `code/` 目录。

安装示例（详见源码仓库）：

```bash
conda create -n anon python=3.10 -y
conda activate anon
pip install torch==2.4.0 --index-url https://download.pytorch.org/whl/cu124
# 其余依赖见源码仓库说明
```

### 5.1 模型权重下载（魔搭 ModelScope）

为保证本仓库轻量（GitHub 端不含任何大文件，仓库体积不变），约 1.5 GB 的模型权重单独托管在**魔搭社区（ModelScope）公开模型仓库**：

- 模型主页：**https://modelscope.cn/models/L13935788333/prosody-cloning-anon**

下载方式（任选其一）：

```bash
# 方式一：ModelScope SDK（推荐，自动放入 ./models）
pip install modelscope
python -c "from modelscope import snapshot_download; snapshot_download('L13935788333/prosody-cloning-anon', cache_dir='./models')"

# 方式二：Git LFS
git lfs install
git clone https://www.modelscope.cn/L13935788333/prosody-cloning-anon.git models
```

也可在模型主页「模型文件」中逐个手动下载。权重目录结构如下（下载后置于仓库 `models/` 下）：

```text
models/
├── anonymization/gan_style-embed/   # GAN 匿名嵌入权重（style-embed_wgan.pt、generated_vectors.pt、settings.json）
├── asr/asr_branchformer_tts-phn_en.zip   # ESPnet2 Branchformer 音素级 ASR
└── tts/                              # FastSpeech2_Multi、Aligner、HiFiGAN_combined、Embedding
```

## 6. 启动与运行

1. 算法服务：已部署于 `http://1.92.108.183:7860`，对外提供 `POST /process`（multipart 字段：`audio` 文件、`method_id`、`parameters` JSON 字符串；返回 `artifacts` JSON），已实测通过；根路径 `/` 保留 Gradio 演示界面。服务由 systemd 单元 `speech-anon` 常驻，开机自启。
2. 前端：克隆本组 Fork 后执行 `npm install && npm run dev`，在「方法集合」中找到「说话人匿名化（韵律克隆）」。
3. 第一次运行：使用样例 `1089_original.flac`，参数 `offset_mode=80_120`。
4. 结果：匿名化 WAV 可在页面预览与下载。

算法配置文件：[`public/methods/group_21_speaker_anon.json`](public/methods/group_21_speaker_anon.json)

## 7. 样例与实际结果

| 样例 | 输入链接 | 输出链接 | 参数 | 观察重点 |
| --- | --- | --- | --- | --- |
| 1089 说话人匿名化 | [1089_original.flac](public/samples/group_21_speaker_anon/1089_original.flac) | [1089_anon_80-120.wav](public/samples/group_21_speaker_anon/1089_anon_80-120.wav) | offset_mode=80_120 | 说话人身份被弱化，语音内容基本可懂 |

## 8. 验证与已知限制

- 实际执行过的测试：五档偏移下，原声→匿名的 EER 约 36.7%–43.3%，PER≈3%，Whisper WER≈0%，F0 Pearson 相关 0.83→0.71，cosine 距离≈1.47。
- 接口状态：`/process` 已部署并实测通过（`http://1.92.108.183:7860/process`，HTTP）；本地 `http://localhost` 前端可直接调用，公网 HTTPS 页面调用时需 HTTPS 反向代理。
- 已知限制：极端偏移下自然度下降；当前接口为同步返回，暂不支持异步任务轮询；算法运行需算法服务器开机（GPU 常驻服务，重启后约 2–3 分钟完成模型加载）。
- 取消请求行为：前端中断后，服务端任务处理与文件清理由算法服务侧实现。

## 9. 附加文档

- [源码与复现工程](https://github.com/13935788333/prosody-cloning-repro)
- [算法代码与接口说明](algorithms/group_21_speaker_anon/README.md)
- [模型权重（魔搭 ModelScope）](https://modelscope.cn/models/L13935788333/prosody-cloning-anon)
