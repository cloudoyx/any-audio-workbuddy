# AnyAudio for WorkBuddy

把本仓库加为插件市场，然后安装 `anyaudio` 插件。

## 安装

在 WorkBuddy 的插件市场里填入本仓库地址（owner/repo），或使用 GitHub Release 里的 zip 包，
也可以直接用 git 地址加分支：`<repo>.git#release`。

装好后重启应用，打开任意任务，对 Agent 说「用 anyaudio 做一段配音」即可。

## 结构

- `.codebuddy-plugin/marketplace.json` —— 市场清单
- `plugins/anyaudio/` —— 插件本体（运行时、技能、命令、启动器）

版本见 `plugins/anyaudio/.codebuddy-plugin/plugin.json`。
