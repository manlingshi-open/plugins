# 漫灵师插件

让你常用的 AI 直接在[漫灵师](https://www.manlingshi.com)里创作：写剧本，建角色和场景，把镜头铺到画布上，报价后生成图片、视频和声音，再剪成片、导出文件。它直接操作你的项目，做好的东西都在项目里，打开就能接着改。

装法也写在[插件页](https://www.manlingshi.com/plugins)上，那里可以一键复制。

## 装上

装好以后浏览器会打开漫灵师的授权页：选一个空间和权限，点“连接”。

### Codex

要 0.147.0 或更新的版本，更早的登录不上：先运行 `codex --version` 看一下，旧的用 `codex update` 更新。

```bash
codex plugin marketplace add manlingshi-open/plugins
codex plugin add manlingshi@open
codex mcp login manlingshi
```

### Claude Code

```bash
claude plugin marketplace add manlingshi-open/plugins
claude plugin install manlingshi@open
claude mcp login plugin:manlingshi:manlingshi
```

### OpenClaw

```bash
openclaw plugins install git:github.com/manlingshi-open/plugins
openclaw mcp add manlingshi --url https://mcp.manlingshi.com/mcp --transport streamable-http --auth oauth --no-probe
openclaw mcp login manlingshi
```

### Hermes Agent

```bash
hermes plugins install manlingshi-open/plugins --enable
hermes mcp login manlingshi
```

### CodeBuddy Code

在会话里运行，再用 `/mcp` 登录：

```
/plugin marketplace add manlingshi-open/plugins
/plugin install manlingshi@open
```

### Kimi Code

在会话里运行：

```
/plugins install https://github.com/manlingshi-open/plugins
/reload
/mcp-config login plugin-manlingshi:manlingshi
```

### Qoder

```bash
qoder plugins marketplace add manlingshi-open/plugins
qoder plugins install manlingshi
```

### WorkBuddy、ChatGPT、Claude 和其他 AI

在它的设置里添加连接器或 MCP 服务，类型选 HTTP，名称填“漫灵师”，地址填：

```
https://mcp.manlingshi.com/mcp
```

只能填请求头的 AI（比如豆包工作的自定义连接器），在漫灵师的“偏好设置 › 访问令牌”里新建访问令牌，照那里的说明填。令牌等于你的账号权限，不要发给别人，也不要写进代码仓库。

## 试一句

- “看看我在漫灵师里有哪些项目，还有多少积分”
- “把第3集拆成镜头，铺到画布上，先别生成”
- “用我传到项目里的那张鞋的图，三个视频模型各跑一版5秒的，我要对比”
- “把第1场的镜头剪成一条，按对白加字幕，导出竖屏的”

## 里面有什么

| 技能 | 用来 |
|---|---|
| `manlingshi` | 找项目、报价、提交、查进度、拿结果，还有改图、超分、撤销、素材库和分享 |
| `short-drama` | 短剧和漫剧：剧本、角色和场景、拆镜头、铺画布 |
| `short-video` | 短视频和创意广告：脚本、商品镜头、几个模型对比 |
| `film-cut` | 把镜头剪成一条：转场、字幕、标题、配乐、导出 |
| `scene-3d` | 给场景搭3D建模，在3D导演台里排走位、架机位 |

## 积分和权限

- 生成会花漫灵师的积分。每次先报价，报价以后由你的 AI 直接提交，提交就扣，漫灵师里不再确认。想自己先点头，跟它说“花积分前先问我”。
- 可以设它每天最多花多少积分，不设就是不限：在“偏好设置 › 访问令牌”里点“改权限”。同一个地方也能去掉“花积分生成”。
- 剪辑和导出不花积分。
- 有几件事它会给你链接，由你自己点：声明推广的品类、确认声音授权、确认小说版权、分享到漫灵师、彻底删除，还有第一次下载时选 AI 生成标识怎么加。
- 画面更大的成片、3D导演台拍图和用自己的显卡，要你开着漫灵师的页面或桌面版，它会告诉你。
- 它在画布上的改动7天内能撤销，删掉的东西先进回收站。
- 连接后，这个 AI 能读到所选空间里的内容，包括人脸和声音，由它的服务商处理，可能在境外。
- 它不能彻底删除内容，也不能充值、注销账号、管理成员、看密钥或改空间设置。
- 连接 90 天到期。随时可以在“偏好设置 › 访问令牌”里断开。

清单和技能文字用 MIT 许可证。漫灵师的服务、名称和图标不在内。

[帮助文档](https://www.manlingshi.com/docs) · [用户协议](https://www.manlingshi.com/legal/terms) · [隐私政策](https://www.manlingshi.com/legal/privacy) · support@manlingshi.com

## English

Manlingshi (漫灵师) is a video creation platform for short dramas, short videos and ads. This plugin connects your own AI to it over MCP: the AI reads and writes your projects, lays out shots on the canvas, quotes and submits image, video and audio generation, builds 3D sets, cuts the film and exports it.

Install it with the commands above, or add `https://mcp.manlingshi.com/mcp` as a remote MCP server (Streamable HTTP) and sign in when the browser opens. You need a Manlingshi account, and the interface is in Chinese. Generation spends credits: every batch is quoted first, then your AI submits it directly and the credits are charged; Manlingshi does not ask you again. You can set how many credits an AI may spend per day (no limit by default), or not let it spend any. A few steps, such as confirming rights to a voice or a novel, publishing a work and deleting for good, are yours alone: the AI gives you a link. What the AI reads in the space you choose is processed by that AI's provider.

The manifests and skills in this repository are MIT licensed. The service, name and logo are not.
