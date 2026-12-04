# 饥困荒野 · 生存手册

一个纯静态的单页攻略站，零构建，推送到 GitHub 即可通过 GitHub Pages 免费上线。

## 页面结构

- `index.html` — 全部内容集中在这一个文件里，CSS 与 JS 内联，用 Hash 路由切换 7 个视图（总览 / 四季 / Boss / 无眼鹿 / 种植 / 天体主线 / 开局清单）
- `404.html` — 找不到页面时的兜底，4 秒后自动回首页
- `favicon.svg` — 站点图标
- `.nojekyll` — 关闭 GitHub Pages 的 Jekyll 处理，避免下划线目录被忽略
- `.github/workflows/deploy-pages.yml` — 推送到 `main` 自动部署

## 上线步骤

1. 在 GitHub 新建一个 **Public** 仓库，例如 `jikun-huangye-guide`（不要勾选 README / .gitignore / license）
2. 把本目录推送到 `main`：

```bash
git init
git add .
git commit -m "deploy"
git branch -M main
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

3. 打开仓库 `Settings → Pages → Build and deployment → Source`，选择 **GitHub Actions**
4. 等 `Actions` 里的工作流转绿（约 30~60 秒），访问 `https://<你的用户名>.github.io/<仓库名>/`

## 常见问题

- **404**：多半是 Pages 的 Source 没选 GitHub Actions，或仓库仍是 Private
- **Actions 红叉**：`Settings → Actions → General → Workflow permissions` 改为 `Read and write permissions` 后重跑
- **内容不更新**：每次 push 会自动重新部署，等一分钟再按 `Ctrl + F5` 强刷

## 内容说明

攻略内容为玩法整理，具体数值以游戏内图鉴和所在版本为准。想改哪一章直接编辑 `index.html` 里对应的 `<section class="view" id="v-xxx">` 区块，改完 push 即可。
