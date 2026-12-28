# qiao-runtime

[Qiao](https://github.com/yuncishuzi/qiao) 要下载的运行时和组件。这里没有源码，文件都在 [Releases](../../releases) 里，每个组件一个 Release；应用按版本自动下载，并用 `SHA256SUMS` 核对，一般不用手动下。

这些都是第三方项目，按各自的许可证分发：

| Release | 内容 | 来源 | 许可证 |
|---|---|---|---|
| `v<版本>` | DeepSeek Harness、Node.js 和依赖 | [deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)、[nodejs.org](https://nodejs.org) | MIT；依赖的许可证在包里 |
| `office-v*` | Python 和文档处理库 | 各自的项目 | 许可证在包里 |
| `bsk-v*` | BrowserSkill | 见 Qiao 仓库的 `internal/app/plugins/browser-skill` | MIT |
| `video-tools-v*` | ffmpeg、ffprobe | macOS：[Martin Riedl](https://ffmpeg.martin-riedl.de)；Windows：[BtbN](https://github.com/BtbN/FFmpeg-Builds) | GPLv3；LGPL（全文和对应源码的位置在该 Release 里） |
| `yt-dlp-latest` | yt-dlp | [yt-dlp](https://github.com/yt-dlp/yt-dlp) | Unlicense |
| `dws-v*`、`dws-guides-v*` | 钉钉命令行工具和它的说明 | [dingtalk-workspace-cli](https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli) | Apache-2.0 |
| `lark-cli-v*` | 飞书命令行工具 | [larksuite/cli](https://github.com/larksuite/cli) | MIT |
| `wecom-cli-v*`、`wecom-cli-guides-v*` | 企业微信命令行工具和它的说明 | [wecom-cli](https://github.com/WecomTeam/wecom-cli) | MIT |
| `tmeet-v*`、`tmeet-guides-v*` | 腾讯会议命令行工具和它的说明 | [tencentmeeting-cli](https://github.com/TencentCloud/tencentmeeting-cli) | MIT |
| `see-models-v*` | 文字识别模型 PP-OCRv6（ONNX） | [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)、[RapidOCR](https://github.com/RapidAI/RapidOCR) | Apache-2.0 |
