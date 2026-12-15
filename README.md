# GPT 娘 · Codex 额度助手

一只会跟着 Codex 窗口走的桌宠。点一下她，就能看到 **5 小时和每周剩余额度**，以及距离重置还有多久。对话开始工作时，她会走到桌前打字，结束后再回到原位。

<p align="center">
  <img src="docs/preview/office.gif" width="476" alt="GPT 娘侧身让位，走到桌前办公，再起身走回原位">
</p>

基于 [MeteorNOX 的 DeepSeek Balance Whale Widget](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget) 和 [Yang-huai406 的 Codex Whale](https://github.com/Yang-huai406/Codex-Whale-Public) 改编。社区项目，与 OpenAI 无官方关联。

## Windows 快速安装

1. 安装并登录 Codex 桌面应用。准备好带 npm 的 [Node.js 24 或更高版本](https://nodejs.org/)。安装器需要支持 `codex plugin add` 的 Codex CLI。
2. 在仓库的 **Releases** 中下载 **GPT-Niang-v0.6.0.zip**。想修改代码也可下载带 `-source` 的压缩包。
3. 在资源管理器里选择“全部解压”。进入解压出的文件夹，双击 **安装插件.cmd**。保留目录结构和隐藏文件，包括 `.codex-plugin` 与 `.mcp.json`。
4. 等待安装完成。首次安装需要联网下载 Electron，安装器会注册插件并为当前 Windows 用户设置自动跟随任务。
5. 打开 Codex。若已开着，请新建一条聊天加载插件工具。确认角色菜单中的数据来源为 **Codex 订阅**。

**已有上游版本的用户**请留意，改编版沿用 `api-balance-whale` 插件标识。安装会更新同名插件。建议先备份数据，保留安装回执。完整安装器会备份现有安装，出现问题时可运行 **回滚本次安装.cmd**。

| 想做什么 | 打开哪个文件 |
| --- | --- |
| 首次安装或升级 | 安装插件.cmd |
| 手动打开挂件 | 启动桌面挂件.cmd |
| 独立显示在桌面上 | 进入独立桌面.cmd |
| 不再随 Codex 启动 | 停用自动跟随.cmd |
| 关闭挂件服务 | 停止挂件服务.cmd |

macOS 保留了上游兼容实现和 `安装 Mac 自动跟随.command`。请先阅读 [macOS 说明](docs/MACOS.md)。本次未在 macOS 真机上验证。

## 她什么时候会换动作？

| 场景 | 角色反应 |
| --- | --- |
| 待机 | 轻轻呼吸、眨眼。按住会害羞抱袖，松开回弹 |
| 对话正在处理任务 | 侧身让出位置，等桌椅到位后走近坐下。打字时偶尔眨眼、思考，点击会抬头回应 |
| 5 小时剩余额度低于 20% | 站着打瞌睡，点一下会迷迷糊糊睁眼 |
| 5 小时或每周额度归零 | 端着空碗等额度恢复 |

点击角色显示第一条气泡，连续点击会随机切换后续台词。点击气泡本身不会换台词。在 **设置 → 声音与气泡** 调整关闭时间，设为 0 时不自动收起。

## 把额度加进自己的气泡

在 **自定义泡泡** 中选择额度模块，或直接把下面两行贴到文本模块里。已有气泡会保留原排版。

```text
5 小时还剩 {quota_5h}，{reset_5h} 后重置
本周还剩 {quota_week}，{reset_week} 后重置
```

额度来自当前登录的 Codex 本地 app-server 的 `account/rateLimits/read`，正常读取最多缓存 60 秒。查询本身无需发送生成请求，也无需把登录令牌贴给桌宠。读取失败时可能显示带过期标记的快照。这里的百分比只反映 Codex 套餐，不能直接换算为消息条数、token 数或 API 现金余额。

## 数据与排查

Windows 标准安装位置为 `%USERPROFILE%\plugins\api-balance-whale`。设置、素材和账本默认存放在 `~/.codex/whale-widget`，也可通过 `WHALE_HOME` 指定。自定义数据路径时，请让手动启动、自动跟随和 MCP 使用同一目录。选择 API 余额功能后，会按相应配置访问提供商接口。

如果双击安装没有成功，可以先在解压目录的 Windows PowerShell 运行预检。

```powershell
node --version
npm --version
node scripts/check-package.mjs
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\install-package.ps1 -CheckOnly
```

反馈问题时请附版本、系统和复现步骤。请先移除账号、密钥、个人路径和聊天内容。详见 [安全说明](SECURITY.md)。

## 开发与打包

源码包包含测试和发布脚本，运行挂件无需重新生成图集。运行以下命令可验证源码并生成 ZIP。构建脚本需要 Python 3.10 或更高版本。

```powershell
node scripts/check-package.mjs
npm test
python -B tests/release-privacy-test.py
python -B scripts/build-release.py --release-tag gpt-niang-v0.6.0
```

生成文件位于 `dist/`。更多细节见 [发布指南](docs/GITHUB_PUBLISHING.md) 和 [更新日志](CHANGELOG.md)。

## 原作者与致谢

- **MeteorNOX（月匠）** 创作了 [原始小鲸鱼挂件](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget)，提供角色交互与气泡等基础设计。
- **Yang-huai406** 维护 [Codex-Whale-Public](https://github.com/Yang-huai406/Codex-Whale-Public)，本项目在其 Codex 桌面适配版基础上修改。基线提交记录在 [SOURCE-INFO.json](SOURCE-INFO.json)。
- **1llysviel** 贡献了 [macOS 适配 PR #128](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/pull/128)。
- 本次改编加入 GPT 娘形象、套餐额度显示、交互气泡和工作状态动画。角色参考图由项目使用者提供，部分表情和动作借助 AI 绘制。

代码沿用 [MIT 许可](LICENSE)。图像、音效及第三方素材的授权范围另见 [来源说明](PROVENANCE.md)、[第三方声明](THIRD_PARTY_NOTICES.md) 和 [上游素材分发说明](docs/MATERIALS-PERMISSION.md)。
