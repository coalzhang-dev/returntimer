# 退货计时管家 · 上架站点

这是 App Store 要求的两份公开页面：

- `index.html`：支持中心首页
- `support.html`：技术支持 / FAQ
- `privacy.html`：隐私政策
- `assets/app-icon.png`：应用图标

## 部署到 GitHub Pages

仓库根目录应为本目录内容（或把本目录作为 `docs/` 发布）。

1. 新建公开仓库 `returntimer`。
2. 推送到 `main`。
3. Settings → Pages → Build and deployment → Deploy from a branch → `main` / `/ (root)`。
4. 等待 Pages 生成，得到：
   - `https://coalzhang-dev.github.io/returntimer/`
   - `https://coalzhang-dev.github.io/returntimer/support.html`
   - `https://coalzhang-dev.github.io/returntimer/privacy.html`
5. 把 `site-config.json` 的 `baseUrl` 和两个 HTML 中的相对链接保持相对即可；App Store Connect 填绝对 URL。

## 本地预览

```bash
python3 -m http.server 8787 -d 09_上架站点
open http://127.0.0.1:8787/
```

## 注意

- 不要加入统计脚本、第三方字体、广告或追踪像素。
- 支持邮箱已填 `593891991@qq.com`；如更换请同步 `site-config.json`、`support.html`、`privacy.html`。
