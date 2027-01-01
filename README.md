# 📥 GitHub 下载小助手

GitHub 页面太复杂，新手不知道该点哪个下载？把链接粘贴进来，这个小工具帮你找出适合你电脑 / 手机的那个文件。

**在线使用**：打开本仓库的 GitHub Pages 页面（或直接双击 `index.html`，单文件、无需安装）。

## 怎么用

1. 粘贴任意一种链接，或者直接输入 `作者/仓库名`：
   - 仓库主页：`https://github.com/microsoft/vscode`
   - Release 页：`https://github.com/yt-dlp/yt-dlp/releases`
   - 指定版本：`https://github.com/作者/仓库/releases/tag/v1.0.0`
   - 单个文件：`https://github.com/作者/仓库/blob/main/文件名`
   - 也可以直接写：`microsoft/vscode`
2. 点「帮我找下载」。
3. 工具会列出最新版本的全部可下载文件（名称、大小、下载次数），并按你当前的系统（Windows / Mac / Linux / 安卓）自动把最匹配的安装包标成 **⭐ 推荐你下这个**。
4. 点「⬇️ 下载」，或者「复制链接」用自己的下载工具下载。

也可以用 `?q=作者/仓库名` 的方式分享直达链接，例如 `index.html?q=microsoft/vscode`。

## 功能

- **自动解析链接**：仓库、Release 列表、指定版本、单个文件、裸 `owner/repo` 都能识别。
- **按系统推荐**：自动识别你用的系统，高亮匹配的安装包（如 Windows 的 `.exe`/`.msi`、Mac 的 `.dmg`、安卓的 `.apk`）。
- **不坑新手**：源码包（Source code）和校验文件（`.sha256` 等）默认折叠，并说明为什么新手不用下。
- **没有 Release 时说清楚**：给出源码 ZIP 下载按钮，并解释成品和源码的区别，建议先看仓库 README。
- **单个文件转直链**：`blob` 链接自动转成 raw 直链下载。
- **复制链接 / git clone 命令**：clone 命令折叠显示，新手可忽略。
- **错误提示说人话**：链接不对、仓库不存在、接口限流、网络问题，都有通俗解释和下一步建议。
- **手机可用**：响应式布局，深色模式自动适配。

## 隐私与安全

- 不收集任何数据，没有统计、没有 Cookie、没有后端服务器。
- 所有请求都从你的浏览器直接发往 GitHub 官方公开接口 `api.github.com`，下载链接也都是 GitHub 官方直链。
- **不使用任何第三方加速镜像**——速度慢是网络问题，镜像站可能篡改文件，请谨慎。
- 与 GitHub, Inc. 无任何关联。

## 说明

- 未登录调用 GitHub API 每小时限 60 次，超限时页面会提示稍后再试。
- 私有仓库无法查询（需要登录权限，本工具不处理登录）。
- 分支名带 `/` 的单个文件链接，raw 直链可能解析不准，属已知限制。

## 本地运行

单文件页面，双击 `index.html` 即可；或起个静态服务器：

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## License

[MIT](LICENSE)
