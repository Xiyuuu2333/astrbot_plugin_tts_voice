# AstrBot Dual-Backend TTS Voice Plugin | 双后端智能语音插件

**English** | [中文](#中文说明)

*(Renamed from `astrbot_plugin_qwen_tts_voice` to `astrbot_plugin_tts_voice` in v2.0 with full MiniMax `speech-2.8-hd` support!)*

A flexible, natural voice reply plugin for AstrBot supporting both **MiniMax T2A v2 (`speech-2.8-hd`)** and **Alibaba Cloud DashScope (`qwen-audio-*-tts-*`)** backends.

### ✨ Key Features
- **Dual TTS Backends**:
  - **MiniMax T2A v2** (`https://api.minimaxi.com/v1/t2a_v2`): Supports `speech-2.8-hd` and rich voices (e.g. `Chinese (Mandarin)_ExplorativeGirl`, `Chinese_sweet_girl_nv1`), adjustable speed (`0.5–2.0x`), 32kHz MP3 output.
  - **Alibaba Cloud DashScope**: Reuses your existing AstrBot Qwen provider key for zero-extra-setup synthesis.
- **Triple Trigger Modes**:
  1. **Explicit Request**: Always replies with voice when the user asks to hear your voice (`发语音`, `念给我听`, etc.).
  2. **Organic Random Voice**: Configurable probability & cooldown for short casual replies (`min_chars`–`max_chars`), skipping URLs and code blocks automatically.
  3. **LLM Tool (`send_voice_message`)**: Lets the LLM decide to send a voice note when the emotional moment fits.
- **Internal Tag Sanitization**: Automatically strips internal XML/companion tags (`<pcre_...>`, `<system_reminder>`, `{"intent": ...}`, `&&meme&&`) before synthesis so metadata is never read aloud.
- **Zero-Memory Test Command**: `/说 <text>` synthesizes and sends a voice clip directly without calling the LLM or polluting chat memory.

---

<a id="中文说明"></a>
## 中文说明

*(原 `astrbot_plugin_qwen_tts_voice` 已于 v2.0 正式更名为 `astrbot_plugin_tts_voice`，全面支持 MiniMax `speech-2.8-hd` 与阿里云百炼双后端！)*

### ✨ 核心特性
- **双语音后端自由切换**：
  - **MiniMax T2A v2（默认推荐）**：原生支持 `speech-2.8-hd` 高清语音模型与丰富音色（如 `Chinese (Mandarin)_ExplorativeGirl`、`Chinese_sweet_girl_nv1`），支持 `0.5~2.0x` 语速调节，直出 32kHz MP3；
  - **阿里云百炼 DashScope**：自动复用 AstrBot 已配置的百炼 Key，零额外配置。
- **三种触发方式**：
  1. **点名必发语音**：识别「发语音 / 念给我听 / 听你声音」等关键词，直接转成语音条；
  2. **日常短句轻度随机语音**：按概率与冷却时间在合适长度的闲聊中自然冒出语音（自动避开网址与代码块）；
  3. **LLM 主动语音工具（`send_voice_message`）**：情绪到位时由大模型主动决定发语音。
- **防念“小抄”自动清洗**：合成前自动剥离 `<pcre_...>`、`{"intent": ...}`、`&&表情&&` 等插件内部标记，且装饰优先级设为 `-50`，绝不把内部标签念出来。
- **无记忆直出试听指令**：发送 `/说 测试台词` 直接合成语音条，不触发 LLM、不污染对话记忆。

## 📄 License
MIT License
