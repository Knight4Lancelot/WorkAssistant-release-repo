# Work Assistant 发布仓库

构建产物分发仓库（自动发布：构建机 `tauri:build` / `tauri:build:release` 构建链）。

- `debug/<版本号>/WorkAssistant.exe` —— 调试版（含 executor），滚动保留最新 20 个版本
- `release/<版本号>/WorkAssistant.exe` —— 外发正式版（X.Y.0 精简版），全部保留
- `voice/WA-Voice-Zipformer-Qwen3-0.6B-x64.exe` —— 离线语音包安装程序（本地语音输入功能需要，文件以 Git LFS 存储）；下载与适配说明见 `voice/README.md`

每个版本目录内是独立完整的 `WorkAssistant.exe` 单文件，可直接运行。

<!-- WA-LATEST-V1 {"schemaVersion":1,"release":{"version":"1.6.0","gitBlobSha":"830f0643658591e9bd342d226b9d154e838f1cba","sha256":"b6987fcf17dd27456fec5e4f6222feed41db84c728198ea6c82ef1983bd4d873","size":104168960,"publishedAt":"2026-12-28T14:26:26.246Z"},"debug":{"version":"1.6.23-debug","gitBlobSha":"95d9314714da7b76c9c43cac4297ccaf30736efb","sha256":"1fa084c10735c6639d42fe8ce0bd37bda126731478c860609b503c5ffa31b651","size":102306304,"publishedAt":"2026-12-29T08:39:17.047Z"}} -->
