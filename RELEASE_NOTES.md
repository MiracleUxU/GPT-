# GPT 娘 · Codex 额度助手 v0.6.0

Windows 用户请下载 **GPT-Niang-v0.6.0.zip**，全部解压后双击 **安装插件.cmd**。需要已登录的 Codex 桌面版、支持插件安装的 Codex CLI，以及带 npm 的 Node.js 24 或更高版本。首次安装需联网下载 Electron。

## 这次有哪些变化

- 对话工作时，GPT 娘会侧身让位、走到桌前坐下打字。结束后起身走回原位。中途取消任务也会调整朝向。
- 5 小时额度低于 20% 时打瞌睡，5 小时或每周额度用尽时端空碗。点击不同状态的角色会触发相应表情。
- 连续点击人物会切换随机气泡，自动关闭时间可调。自定义气泡支持订阅剩余百分比和重置倒计时。
- 优化动作图集体积，保留摸头过渡帧和原有的待机、打字、打瞌睡循环。

源码和测试请下载 **GPT-Niang-v0.6.0-source.zip**。可用同名的 `.sha256` 文件核对下载内容。

沿用上游插件标识，安装前请备份已有设置。macOS 兼容代码已保留，本次未进行真机验证。本项目基于 [MeteorNOX 原作](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget) 和 [Yang-huai406 的 Codex 适配](https://github.com/Yang-huai406/Codex-Whale-Public) 改编，感谢 [1llysviel 的 macOS 贡献](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/pull/128)。
