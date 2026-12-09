# 你好，我是 BB-fat 👋

我在 Moonshot AI（月之暗面）担任 Tech Staff，之前在腾讯微信做全栈前端开发。

我喜欢用 Rust 给日常软件写接口。最早给 Node.js 写过调用 macOS Spotlight 的模块，后来又给 Rust 写了一版。最近做的 `icloud-cli` 也出于类似的兴趣：让 AI 助手能查日历、找联系人，再把约好的事写回日历。

## 我做的工具

| 项目 | 能用它做什么 |
| --- | --- |
| [icloud-cli](https://github.com/BB-fat/icloud-cli) | 从命令行读写 iCloud 日历、查询通讯录和邮件。默认输出 JSON，创建日程前可以先预览。 |
| [browser-use-rs](https://github.com/BB-fat/browser-use-rs) | 在 Rust 里通过 Chrome DevTools Protocol 操作浏览器，也可以启动内置的 MCP 服务，让 AI 助手操作页面。 |
| [mdquery-rs](https://github.com/BB-fat/mdquery-rs) | 在 Rust 程序里直接查询 Spotlight，比如按文件类型和修改时间找出 Mac 上最近改过的 PDF。 |

## 近期的开源贡献

- **[MotionHarness](https://github.com/MotionHarness/motionharness)** 是一个和 AI 一起做动态图形的工作台。我给 Studio 加了自定义域名和反向代理支持，方便从自己的域名打开工作台。[相关 PR](https://github.com/MotionHarness/motionharness/pull/40)
- **[Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill)** 让 AI 助手使用已经登录的浏览器。我加了 `--no-focus`，让助手打开窗口时不抢焦点，也给截图加了备用方式。[窗口行为](https://github.com/Tencent/BrowserSkill/pull/87) · [截图改动](https://github.com/Tencent/BrowserSkill/pull/83)

工具之外，我还做了个小游戏。对面可能是二舅妈，也可能是大学同学，你得靠聊天猜出对方是谁。[认亲大侦探](https://github.com/BB-fat/who-is-who)

可以通过邮件找到我：[bbfat3047@qq.com](mailto:bbfat3047@qq.com)。
