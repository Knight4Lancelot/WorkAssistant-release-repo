# Work Assistant 发布仓库

构建产物分发仓库（自动发布：构建机 `tauri:build` / `tauri:build:release` 构建链）。

- `debug/<版本号>/WorkAssistant.exe` —— 调试版（含 executor），滚动保留最新 20 个版本
- `release/<版本号>/WorkAssistant.exe` —— 外发正式版（X.Y.0 精简版），全部保留
- `voice/WA-Voice-Zipformer-Qwen3-0.6B-x64.exe` —— 离线语音包安装程序（本地语音输入功能需要，文件以 Git LFS 存储）；下载与适配说明见 `voice/README.md`

每个版本目录内是独立完整的 `WorkAssistant.exe` 单文件，可直接运行。

<!-- WA-LATEST-V1 {"schemaVersion":1,"release":{"version":"1.6.0","gitBlobSha":"f41eea387987be93423a5ca16c307770ac503e9f","sha256":"1530478207fdd1edf8db0e4258320a1c2ac145477f7098afd241f0e04d8dad10","size":104169472,"publishedAt":"2026-12-28T14:21:42.625Z"},"debug":{"version":"1.6.20-debug","gitBlobSha":"574acde7f6e6fefe897198510aab2a91972577c3","sha256":"1515f4cec0e059435ac182fdf3dcf0587b14d16a5aca083c6550d4ebb061d8fe","size":104142848,"publishedAt":"2026-12-28T14:25:05.181Z"}} -->
