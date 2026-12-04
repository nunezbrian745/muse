# 工具与知识收藏库

Muse 每三天收集更新（语音克隆/配音、视频生成、PPT·PDF 办公）。同步副本存于 GitHub 私有仓库 nunezbrian745/my-toolbox-collection。

## 语音合成 / 克隆 / 配音

- **VoiceStudio** — https://github.com/debpalash/VoiceStudio — 开源本地语音克隆/配音/听写工具，免费；5070Ti 笔记本可跑，主力引擎 OmniVoice（600+语言零样本克隆，需≥6GB显存）、中文加 CosyVoice3、转写用 faster-whisper-large-v3-turbo。（2026-12-03）
- **OmniVoice** — https://github.com/k2-fsa/OmniVoice — VoiceStudio 默认 TTS 模型，零样本克隆、跨语言；CC-BY-NC 非商业许可。（2026-12-03）
- **KittenTTS** — https://github.com/KittenML/KittenTTS — 轻量英文 TTS，CPU 可跑。（2026-12-03）
- **MOSS-TTS-Nano** — https://github.com/OpenMOSS-Team/MOSS-TTS-Nano-100M — 轻量多语言 TTS，支持中文。（2026-12-03）
- **VoxCPM / VoxCPM2** — https://github.com/OpenBMB/VoxCPM — 面壁智能开源的语音克隆模型，30 种语言+粤语/四川话等方言，48kHz 输出；Apache-2.0 可免费商用（比 OmniVoice 的非商业许可宽松）；2B 参数约需 8GB 显存，5070Ti（12GB）可跑；适合想商用或做中文配音的人。（2026-12-04）
- **Qwen3-TTS** — https://github.com/QwenLM/Qwen3-TTS — 阿里通义开源 TTS，Apache-2.0 可商用；3 秒音频即可克隆，另有 9 种内置音色和用文字描述捏新声音；有 0.6B 小版（约 3.7GB 显存）和 1.7B 版，5070Ti 轻松跑，CPU 也能跑只是慢；适合中文配音和快速试音。（2026-12-04）

经验：
- 5070Ti（50系）装 CosyVoice 要用 CUDA 12.8 的 PyTorch，老版本跑不了。
- VoiceStudio 克隆参考音频 3–10 秒最佳，带台词文本效果更好。
- 去音乐留人声可用 demucs（--two-stems=vocals），输出转 WAV 单声道 24kHz 最合 VoiceStudio。
- VoiceStudio 现稳定版 v0.5.8（2026-11-12），我们云端跑的 0.5.9-beta.12 是 Beta 通道；v0.5.8 起 OmniVoice 支持 Vulkan 显卡，5070Ti 没问题。（2026-12-04）
- 选语音模型先看许可：OmniVoice 是 CC-BY-NC 非商业，要商用优先 VoxCPM2 / Qwen3-TTS（都是 Apache-2.0）。（2026-12-04）

## 视频生成

- **Toonflow** — https://github.com/HBAI-Ltd/Toonflow-app — 开源 AI 短剧/漫剧制作工作台（MIT 免费）：剧本、分镜、角色、场景、视频片段全放一张无限画布上连线管理，改一处不动其他，角色一致性好管；软件免费，但生成要自备模型 API 或本地 ComfyUI；5070Ti 可跑本地模型路线；正对小说改短剧这条线。（2026-12-04）

## PPT / PDF 办公

- **dashi-ppt-skill** — https://github.com/chuspeeism/dashi-ppt-skill — 多主题 PPT 生成 skill，已适配为 Muse 自定义 skill dashi_ppt。（2026-11-27）
- **universal-imagegen-agent** — https://github.com/SnowSky1/universal-imagegen-agent — Codex imagegen 工作流，已适配为 Muse 自定义 skill universal_imagegen。（2026-11-27）

经验：
- 正式材料长中文（校名等）不要用生图，会写错字；用 PPT/文档排版保证文字准确。
- （每三天收集补充）
