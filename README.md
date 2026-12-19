# Wendy · 个人作品集

刘佳艳 Wendy 的静态个人介绍与产品作品集，包含公开演示、本地经历问答和 PDF 简历。

## 发布到 GitHub Pages

1. 把本目录内容推送到公开仓库的 `main` 分支，包括 `.github/workflows/pages.yml`。
2. 仓库 **Settings → Pages → Build and deployment → Source** 选择 **GitHub Actions**。
3. 在 Actions 中运行 **Publish Wendy portfolio**。后续推送到 `main` 会自动更新。
4. 发布成功后，Settings → Pages 显示正式网址。项目站通常形如 `https://用户名.github.io/仓库名/`。

构建时自动适配正式网址、仓库子路径、分享元数据、报告图表资源、404 返回路径，以及 PDF 简历扩展名。无需填写账号密码或访问令牌到代码中。

## 本地验证构建

```sh
python3 tools/prepare_pages.py --base-url https://example.github.io/wendy-portfolio --output _site
python3 -m http.server 8000 --bind 127.0.0.1 --directory _site
```

发布产物在 `_site/`；源码保留原配置，实际 Pages 构建生成对应的正式链接。

## 文件说明

- `index.html`：主页。
- `assets/`：脚本、样式、图片、字体与简历。
- `report/`：使用样例数据的产品流程和报告演示。
- `wendy-offline.html`：独立阅读页；在线 Demo、完整音乐和简历链接仍需联网。
- `tools/prepare_pages.py`：无额外依赖的 Pages 构建脚本。
- `_headers`：其他静态托管平台的兼容配置；GitHub Pages 不使用此文件。

GitHub Pages 发布的是公开网站，但中国大陆不同网络的可达性与速度可能不同。需要更稳定的大陆访问时，可另外使用合适的托管与域名/CDN；不要把「已公开」理解为所有网络都保证可访问。

问答助手默认使用本地知识库，不调用在线模型，也不上传输入。JD 功能是公开经历的关键词检索，不是招聘匹配概率。业务数字、预估口径和履历信息沿用提供的资料；Demo 不连接真实业务后端。
