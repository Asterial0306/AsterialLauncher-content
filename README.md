# AsterialLauncher-content

AsterialLauncher 的远程内容仓库，用于存放启动器公告与版本更新信息，不随安装包一起分发。

## 目录结构

- `announcements/index.json`：公告分页索引
- `announcements/pages/page-*.json`：每页公告摘要列表
- `announcements/items/*.md`：公告正文，按需加载
- `announcements/images/*`：公告图片（可选）
- `updates/stable.json`：稳定版更新清单，由启动器发布工作流自动更新
- `updates/notes/*.md`：各版本更新日志，按需加载

## 访问地址

启动器按以下顺序依次尝试，单条线路超时后自动切换到下一条：

1. Raw：`https://raw.githubusercontent.com/Asterial0306/AsterialLauncher-content/main/`
2. GitHub Pages：`https://asterial0306.github.io/AsterialLauncher-content/`
3. jsDelivr：`https://cdn.jsdelivr.net/gh/Asterial0306/AsterialLauncher-content@main/`

## 发布新版本

在 `AsterialLauncher` 仓库推送 `v*` 标签（或在 Actions 中手动运行 `AsterialLauncher release` 并填写版本号）即可自动构建安装包、创建 GitHub Release，并在配置了 `CONTENT_REPO_TOKEN` Secret 后更新 `updates/stable.json`。更新日志可提前写入 `updates/notes/<version>.md`。