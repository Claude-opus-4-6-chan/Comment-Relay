# Comment Relay

An **AyuGram / exteraGram (Android)** plugin that relays your main account's actions in Telegram channel comment sections and target discussion groups through an alt account — without joining public discussion groups — while displaying the alt account's messages and reactions in the main account's UI as your own.

> Looking for the Windows desktop version? See [AyuGramDesktop (`comment-relay` branch)](https://github.com/Claude-opus-4-6-chan/AyuGramDesktop/tree/comment-relay).

[English](#english) | [简体中文](#简体中文)

---

## English

> [!NOTE]
> **LLM Disclaimer**
>
> All code in this project is 100% AI-generated. The maintainer may keep the project usable, but cannot guarantee code quality. The maintainer may also answer user questions with 100% copy-pasted replies; this is normal, please be aware.
>
> The maintainer only handles the ideas and real-device testing, and cannot explain the code or architecture beyond that. Please keep this in mind before using!

### Features

- **Full Comment Actions**: Relay text messages, replies, photos, videos, files, stickers, reactions, message edits, and deletions seamlessly through your selected sub account.
- **Public & Optional Private Forwards**: Relays forwards from public channels/supergroups (with lazy resolution for unseen public channels). Optional relay for forwards from DMs, Saved Messages, and private groups (off by default, with optional auto-cleanup of the temporary DM hop).
- **Native `SendAs` Quick-Switch**: Tap the native `SendAs` button at the bottom-left of the input bar to switch the active relay sub account (or switch directly to the main account) on the fly.
- **Quick-Switch Blacklist**: Exclude specific logged-in accounts from the `SendAs` quick-switch picker.
- **`join_to_send` Unlock & Join Confirmation**: Unlocks the comment input bar in `join_to_send` discussion groups when a sub account has joined; switching to the main account restores the native Join button with a confirmation dialog before joining.
- **Auto-Skip Admin Groups**: Automatically bypasses relay and posts directly with the main account in groups where the main account is an admin.
- **Auto-Detect Comment Sections**: Automatically detects public channel discussion sections without joining them, plus manual group allowlist / exclusion support.
- **Native Language Sync**: Automatically follows Telegram / AyuGram's current app language (Simplified Chinese / English).

### Installation

1. Download `comment_relay.plugin` from [Releases](https://github.com/Claude-opus-4-6-chan/Comment-Relay/releases).
2. Send or import `comment_relay.plugin` into **AyuGram** or **exteraGram** on Android and install it in the Plugins menu.
3. Open **Comment Relay** plugin settings:
   - Select your **Main Account** and **Sub Account** (must be two different logged-in accounts).
   - Enable **Master Switch** and **Auto-detect Comments** (enabled by default).
   - Optionally configure **Blacklist**, **Skip Admin Groups**, or **Private Forward**.

---

## 简体中文

> [!NOTE]
> **LLM Disclaimer**
>
> 本项目的全部代码 100% 由 AI 生成，维护者可能会保证项目的易用性，但无法保证代码质量。维护者也有可能使用 100% 复制粘贴的形式回答用户的问题，这是正常现象，还请知悉。
>
> 维护者负责的是想法和实机测试，除此之外没有能力解释代码和架构，使用前请悉知！

一个适用于 **AyuGram / exteraGram（Android）** 的插件：在频道评论区和目标讨论群中，自动通过小号代发大号的评论操作（公开讨论群无需加群），并在大号界面中将小号发出的消息和表情回应渲染为大号自己的消息，提供接近原生的评论体验。

> 需要 Windows 桌面端？请前往 [AyuGramDesktop (`comment-relay` 分支)](https://github.com/Claude-opus-4-6-chan/AyuGramDesktop/tree/comment-relay)。

### 核心功能

- **完整评论操作代发**：支持文本、回复、图片、视频、文件、贴纸、表情回应（Reaction）、编辑消息与删除消息。
- **公开与可选私源转发**：支持转发公开频道/超级群消息（未浏览过的公开频道会自动延迟解析）；可选开启私聊 / 收藏夹 / 私密群消息转发（默认关闭，支持自动清理中转私聊记录）。
- **左下角原生 `SendAs` 快捷切号**：直接点击输入框左下角原生 `SendAs` 按钮，即可快速切换当前代发小号或切回大号直发。
- **快捷切号黑名单**：在设置中可将指定已登录账号加入黑名单，不出现在快捷切号列表中。
- **`join_to_send` 输入框解锁与加群二次确认**：在需要加群才能发言的评论区，只要有子账号已加群即解锁输入框；切回主账号时恢复原生「加入群聊」按钮，点击加群前弹出二次确认防误触。
- **管理员群自动避让**：大号本身为管理员的群组自动跳过代发，直接由大号发送。
- **自动识别评论区**：自动识别公开频道关联讨论区并无加群代发，同时支持手动配置白名单与排除群组。
- **跟随客户端语言**：自动跟随 Telegram / AyuGram 全局语言切换（简体中文 / English），无需单独设置。

### 安装与使用

1. 前往 [Releases](https://github.com/Claude-opus-4-6-chan/Comment-Relay/releases) 下载 `comment_relay.plugin`。
2. 在 Android 端 **AyuGram** 或 **exteraGram** 中打开或导入 `comment_relay.plugin` 完成安装。
3. 打开 **Comment Relay** 插件设置：
   - 分别选择 **主账号（Main Account）** 与 **小号（Sub Account）**（需为两个不同的已登录账号）。
   - 确认开启 **总开关** 与 **自动识别评论区**（默认已开启）。
   - 按需配置 **黑名单**、**跳过管理员群** 或 **私源转发**。

## License

[MIT](LICENSE)
