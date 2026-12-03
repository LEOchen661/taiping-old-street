# 太平老街 · 光阴切片

长沙太平老街图文滚动站点，三章结构：百年回响 / 滚烫人间 / 时空交叠。

## 开发与部署工作流（VS Code → GitHub → Cloudflare）

```
┌──────────────┐   git commit / push   ┌──────────────┐   自动部署   ┌──────────────┐
│   VS Code    │ ───────────────────▶ │    GitHub    │ ──────────▶ │  Cloudflare  │
│  本地编辑     │   main 分支           │ taiping-old- │  Pages 直连  │   Pages 上线  │
└──────────────┘                       │   street     │              └──────────────┘
                                       └──────────────┘
```

### 1. 本地（VS Code）

- 用 VS Code 打开本文件夹：`C:\Users\LEOchen\Desktop\太平`
- 预览：安装 Live Server 插件后右键 `index.html` → Open with Live Server
- 修改后在「源代码管理」面板提交，或用命令行：

```bash
git add .
git commit -m "说明本次改动"
git push origin main
```

### 2. GitHub 托管

- 仓库：https://github.com/LEOchen661/taiping-old-street
- 分支：`main` 为发布分支；推送到 `main` 即触发 Cloudflare 自动部署
- 纯静态站点，无构建依赖

### 3. Cloudflare Pages 自动部署

- 线上地址：https://taiping-old-street.pages.dev/
- 部署方式：Cloudflare Pages 直连 GitHub 仓库
- 构建命令：留空（静态站点无需构建）
- 构建输出目录：`.`（仓库根目录）
- 关联仓库：`LEOchen661/taiping-old-street`，生产分支 `main`
- 每次 push 到 `main`，Cloudflare 自动拉取并发布；可在 Pages 控制台查看部署记录与线上地址

### 4. 图片托管：Cloudinary CDN

- 39 张章节配图已上传到 Cloudinary，页面直接引用 `https://res.cloudinary.com/hp0p1w5z/image/upload/<hash>.webp`
- 本地 `*.webp` 仅作备份，不纳入版本库，也不随 Pages 部署
- 上传工具与凭证位于 `.cloudinary-tools/`（已被 `.gitignore` 忽略）：`upload.js` 批量上传、`rewrite.js` 回填链接、`cloudinary-map.json` 文件名到 CDN URL 的映射

## 目录结构

| 路径 | 说明 |
| --- | --- |
| `index.html` | 站点入口与页面结构 |
| `style.css` | 暗黑文艺风样式（含移动端适配） |
| `pages.config.json` | Cloudflare Pages 部署配置（输出目录为根目录） |
| `README.md` | 项目与工作流说明 |

## 未纳入版本库的本地文件

- `*.webp`：本地图片备份，已托管到 Cloudinary CDN
- `.cloudinary-tools/`：Cloudinary 上传脚本、凭证与映射（含 `.env` 密钥，勿提交）
- `Untitled-2.html`：旧备份副本，与 `index.html` 重复，不参与发布
- `convert_to_webp.py`：图片格式转换脚本，仅本地工具用途
