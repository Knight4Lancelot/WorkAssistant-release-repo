# WA 离线语音包：下载与适配说明

Work Assistant（以下简称 WA）的「本地语音输入」功能需要一套离线识别资源。这套资源**不包含在 WA 主程序里**，需要单独安装。本文档说明如何下载、安装、验证，以及遇到问题时如何处理。

- 安装程序：`voice/WA-Voice-Zipformer-Qwen3-0.6B-x64.exe`
- 大小：938,620,161 字节（约 895 MB）
- SHA-256：`2BF5772DD951091CF129D07782F277C61A0B8C3E9492E8D91FCBBC2F96B582E6`
- 存储方式：文件以 Git LFS 存储，仓库中只保存一个很小的指针文件

## 1. 系统要求

| 项目 | 要求 |
|---|---|
| 操作系统 | Windows x64（Windows 10 / 11） |
| WA 版本 | 1.5.88-debug 或更高。语音输入功能从这一版本开始提供 |
| 磁盘空间 | 约 1.03 GiB |
| 其他 | 需要麦克风。不需要联网、Node.js、Python 或独立显卡，识别全部在本机 CPU 上完成 |

注意：`release/` 目录下的正式版目前是 1.5.0，**不包含**语音输入功能。使用语音输入请从 `debug/` 目录获取 1.5.88-debug 或更新的版本。

## 2. 快速开始（三步）

1. **获取 WA 主程序**：从本仓库 `debug/<版本号>/WorkAssistant.exe` 下载并运行。
2. **安装语音包**：运行 `WA-Voice-Zipformer-Qwen3-0.6B-x64.exe`。它只对当前 Windows 用户生效，不需要管理员权限，安装过程中不联网，也不修改 WA 的设置。安装前请先结束正在进行的听写。
3. **确认安装成功**：打开 WA，进入「全局设置 → 快捷键 → 本地语音输入」，应显示「已启用高精度听写 · Qwen3-ASR 0.6B」。

## 3. 使用方法

1. 把光标放到要输入文字的位置。
2. 按 `Alt+V` 开始说话，屏幕边缘会出现流光和实时字幕。
3. 再按一次 `Alt+V` 结束。全文会复制到系统剪贴板，并尝试粘贴到当前的输入框。不会自动按回车。

识别结果在后台优化期间（说话停顿后，或结束听写后），底部胶囊右侧会显示「正在优化语音输入内容…」，提示消失即表示优化完成。

默认快捷键可以在「全局设置 → 快捷键」中修改。没有识别到语音时，剪贴板不会被修改。

## 4. 下载方式

### 方式一：网页下载

打开本仓库页面，进入 `voice/` 目录，点击 `WA-Voice-Zipformer-Qwen3-0.6B-x64.exe` 下载。

### 方式二：PowerShell 命令下载

把下面的内容整体复制到 PowerShell 中执行即可，不需要安装 Git。文件会保存到当前用户的「下载」文件夹，下载完成后自动校验，最后一行输出 `True` 表示文件完整。

```powershell
$ProgressPreference = 'SilentlyContinue'
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
$repo = 'LancelotFun/Work-Assistant-release-repo'
$sha  = '2bf5772dd951091cf129d07782f277c61a0b8c3e9492e8d91fcbbc2f96b582e6'
$size = 938620161
$out  = "$env:USERPROFILE\Downloads\WA-Voice-Zipformer-Qwen3-0.6B-x64.exe"
# 安装程序以 Git LFS 存储：先向仓库查询它的真实下载地址，再下载
$body = @{ operation = 'download'; transfers = @('basic'); objects = @(@{ oid = $sha; size = $size }) } | ConvertTo-Json -Depth 5 -Compress
$batch = Invoke-RestMethod -Method Post -Uri "https://gitcode.com/$repo.git/info/lfs/objects/batch" -ContentType 'application/vnd.git-lfs+json' -Headers @{ Accept = 'application/vnd.git-lfs+json' } -Body $body
Invoke-WebRequest -Uri $batch.objects[0].actions.download.href -OutFile $out
(Get-FileHash $out -Algorithm SHA256).Hash -eq $sha.ToUpper()
```

文件约 895 MB，下载时间取决于网速。如果下载中断，重新执行同样的命令即可。这段命令已在 Windows 自带的 PowerShell 5.1 下实测通过。

### 方式三：Git 克隆

文件以 Git LFS 存储，克隆前需要先安装 Git LFS（<https://git-lfs.com>），否则取到的只是一个指针文件：

```bash
git lfs install
git clone https://gitcode.com/LancelotFun/Work-Assistant-release-repo.git
```

## 5. 安装了哪些文件

安装位置是 `%LOCALAPPDATA%\WorkAssistant\voice-v1`，共 13 个资源文件和 3 个许可文件。

流式识别（实时字幕）所需的文件，以及第二遍识别前使用的降噪模型，位于 `voice-v1` 根目录：

| 文件 | 大小（字节） | SHA-256 |
|---|---|---|
| encoder.onnx | 80,530,659 | E92DF89D84AE5CB1571A2489C85D5D385C31FB8022892A240BD8C4C301B3ECC8 |
| decoder.onnx | 13,876,468 | D91B63C84F27F1D822244CED4CC2B9F7FB8A60A328F13B860408B8889DD0A0ED |
| joiner.onnx | 3,259,918 | 16E901969495D5704A27A929E396A2FF9CC6FBFDEAFDC6418E8C88B370113AF6 |
| tokens.txt | 56,317 | A8E0E4EC53810E433789B54A5C0134A7EAA2FFCA595A6334D54C00DA858841D3 |
| gtcrn_simple.onnx（降噪模型） | 535,638 | E77603AC0C23DAC3227DD2D7135B3A585CBEE2679048AECFA886657D3AE1B534 |
| onnxruntime.dll | 17,799,168 | 7F66F939A881BAF4F46A2216496798EDF4A1429878B646D12674AA62F27D8A25 |
| sherpa-onnx-c-api.dll | 5,864,960 | ED3560D8ABD22766F97C873C00E51701FA92BE2A2B9A20646E21A8CDE681FB6A |

高精度识别（结束听写后的优化）所需的文件，位于 `voice-v1\qwen3-asr` 目录：

| 文件 | 大小（字节） | SHA-256 |
|---|---|---|
| conv_frontend.onnx | 44,148,281 | D22DC4423E0940E49884E903D2EA2F7E5567C14FC1AED97E4E26D6B8F208EF9E |
| encoder.int8.onnx | 182,491,662 | 60748D3E6744A57C9C91E1B17424A6C2990567E8ADCEB0783940C03ED98FA9D9 |
| decoder.int8.onnx | 755,914,231 | 4F6885BE5959AE26AF3089D38EE7972C5FAFBEEB1CF8D5E76EAB6D8B61CA5771 |
| tokenizer/vocab.json | 2,776,833 | CA10D7E9FB3ED18575DD1E277A2579C16D108E32F27439684AFA0E10B1440910 |
| tokenizer/merges.txt | 1,671,853 | 8831E4F1A044471340F7C0A83D7BD71306A5B867E95FD870F74D0C5308A90D4D5 |
| tokenizer/tokenizer_config.json | 12,487 | 4942D005604266809309CABC9F4E9CB89CE855D59B14681FDC0E1CC62EA26C4C |

可以用下面的命令核对安装后的文件是否完整，把 `<文件路径>` 换成实际路径：

```powershell
Get-FileHash '<文件路径>' -Algorithm SHA256
```

## 6. 常见问题

| 现象 | 原因与处理 |
|---|---|
| 按快捷键后提示「未安装离线语音包」 | 语音包没有安装，或安装目录被移动。重新运行安装程序 |
| 设置页显示「尚未安装离线语音包」 | 同上。安装完成后重新打开设置页 |
| 设置页显示「已启用基础流式听写」 | 只安装了流式识别部分。运行完整安装程序即可补齐高精度模型 |
| 提示「无法读取麦克风」 | 检查 Windows 的麦克风权限，以及默认录音设备是否可用 |
| 提示「无法加载识别模型」 | 运行库或模型文件损坏。重新运行安装程序 |
| 按快捷键没有反应 | 快捷键可能被其他程序占用。到「全局设置 → 快捷键」改用其他组合键 |
| 识别结果里有错别字 | 口音、噪声或含糊的表达会影响准确率。模型对盘符和常见开发术语做了优化，其余内容请安装后在输入框中修改 |

关于隐私：音频只在本机处理，WA 不保存录音，也不保存转写历史。Windows 的剪贴板历史和同步功能可能会保留复制的内容。

## 7. 给维护者：如何更新语音包

语音包的源文件、下载校验规则和安装包脚本都在 WA 源码仓库中：

| 操作 | 命令（在源码仓库根目录执行） |
|---|---|
| 下载并安装完整语音包 | `npm run prepare-voice` |
| 只安装流式识别部分 | `npm run prepare-voice -- --basic` |
| 校验已安装的语音包 | `npm run prepare-voice -- --check` |
| 复用本机已有的模型压缩包 | `npm run prepare-voice -- --qwen-archive=<压缩包路径>` |
| 制作安装程序 | `npm run build:voice` |

`build:voice` 生成的安装程序位于 `src-tauri/target/release/bundle/voice/`。更新本目录的步骤：

1. 用新生成的安装程序替换 `voice/` 目录下的同名文件。文件以 Git LFS 存储，需要先执行 `git lfs install`。
2. 重新计算安装程序的 SHA-256，更新本文档开头和第 4 节中的值。
3. 如果模型版本有变化，同步更新第 5 节中的文件清单。

更新模型会占用 GitCode 的 Git LFS 存储配额。代码仓库的配额有限，更换模型版本后请留意用量。

## 8. 第三方组件与许可

| 组件 | 版本 | 来源 | 许可 |
|---|---|---|---|
| Zipformer 中英双语流式识别模型 | — | <https://huggingface.co/pfluo/k2fsa-zipformer-chinese-english-mixed> | 随 sherpa-onnx 项目发布 |
| Qwen3-ASR-0.6B（ONNX INT8 转换版） | 0.6B | <https://github.com/k2-fsa/sherpa-onnx/releases>（`sherpa-onnx-qwen3-asr-0.6B-int8-2026-03-25`） | 随 sherpa-onnx 项目发布 |
| sherpa-onnx | 2.0.4 | <https://github.com/k2-fsa/sherpa-onnx/tree/v2.0.4> | Apache License 2.0 |
| ONNX Runtime | 1.28.2 | <https://github.com/microsoft/onnxruntime/tree/v1.28.2> | MIT |

许可全文随安装程序安装在 `voice-v1\licenses\` 目录。
