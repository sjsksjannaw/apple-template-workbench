# Studio · 电子模板工作台

极简、轻量的 Apple 风格静态前端。使用原生 HTML / CSS / JavaScript，无需 npm 安装或构建。

## 页面
- `index.html`：模板工作空间 / 模板库。
- `birthday.html`：生日祝福卡编辑器（三栏信息结构、表单、风格切换、照片上传、实时预览、导出）。
- `assets/app.css`：统一视觉、响应式样式。
- `assets/editor.js`：Canvas 绘制、本地草稿、照片、PNG 导出。
- `assets/home.js`：移动端侧栏交互。

## 运行
直接双击 `index.html` 可体验。更推荐在项目目录运行：
```bash
python -m http.server 8000
```
访问 http://localhost:8000 。

## 部署
GitHub Pages：上传全部文件到仓库根目录 → Settings → Pages → Deploy from a branch → `main` / `root`。
Cloudflare Pages：连接 Git 仓库 → Framework preset 选 None → Build command 留空 → Output directory `/`。

## 本地数据
- 编辑内容、皮肤和上传照片保存在当前浏览器 localStorage。
- 8MB 单张照片上限；浏览器存储空间不足时可能无法持久保存照片。
- 更换浏览器/域名或清除站点数据后，草稿不会同步。
- 任何人都可以在本地修改前端代码，因此当前版本不提供真正的付费权限控制。

## 版本边界
第一版没有账号、数据库、支付和云端照片存储。感谢与鼓励、生活拼贴仅作为未开放入口。后续可在复用编辑器结构的基础上增加第二主题，再引入服务端账号、云端草稿与可信的付费导出权限。
