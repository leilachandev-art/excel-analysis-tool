# 🚀 Render 部署完整流程（详细版）

本指南对应 `render-deploy` 文件夹内的文件，跟着做即可上线。全程约 10 分钟，完全免费。

---

## 准备工作

`render-deploy` 文件夹已包含：
```
render-deploy/
├── index.html      ← 工具主文件
├── render.yaml      ← Render 自动配置文件
├── .gitignore
└── README.md
```

你只需要两个账户（都免费）：
- GitHub 账户：https://github.com/signup
- Render 账户：https://render.com（可直接用 GitHub 登录）

---

## 第一步：把文件传到 GitHub

### 方法 A：网页拖拽上传（推荐，不需要装任何软件）

1. 登录 https://github.com
2. 右上角点击 **+** → **New repository**
3. 填写：
   - Repository name: `excel-analysis-tool`
   - 选择 **Public**
   - 不要勾选 "Add a README file"
4. 点击绿色按钮 **Create repository**
5. 在新页面中点击 **uploading an existing file**
6. 把 `render-deploy` 文件夹里的 **4 个文件全部拖进去**：
   - `index.html`
   - `render.yaml`
   - `.gitignore`
   - `README.md`
7. 页面下方点击绿色按钮 **Commit changes**

完成后，你的仓库地址类似：
```
https://github.com/你的用户名/excel-analysis-tool
```

### 方法 B：命令行上传（如果你熟悉 Git）

```bash
cd render-deploy
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/你的用户名/excel-analysis-tool.git
git push -u origin main
```

---

## 第二步：在 Render 上用 Blueprint 一键部署

因为文件夹里已经有 `render.yaml`，Render 可以自动读取配置，不需要手动填任何参数。

1. 登录 https://render.com（建议用 "Sign in with GitHub"，一步完成授权）
2. 点击右上角 **New +** → 选择 **Blueprint**
3. 在仓库列表中找到并选择 `excel-analysis-tool`
   - 如果没看到，点击 **Configure account** 授权 Render 访问该仓库
4. Render 会自动检测到 `render.yaml`，显示服务名 `excel-analysis-tool`
5. 点击 **Apply**
6. 等待 1-3 分钟，状态变为绿色 **Live** 即部署成功

---

## 第三步：获取访问链接

部署成功后，Render 会显示你的网址：
```
https://excel-analysis-tool.onrender.com
```

（如果这个名字已被别人占用，Render 会自动加后缀，例如 `excel-analysis-tool-abcd.onrender.com`）

点击链接测试，确认页面正常显示、能上传 Excel 文件并生成图表。

---

## 第四步：分享给其他人

直接把链接发给同事：
```
Excel 数据分析工具，直接打开使用，无需安装：
https://excel-analysis-tool.onrender.com
```

数据说明：所有 Excel 解析和图表渲染都在**访问者自己的浏览器**里完成，文件不会上传到任何服务器，可以放心分享给同事使用。

---

## 以后如何更新工具

1. 在本地修改 `index.html`
2. 回到 GitHub 仓库页面 → 点击 `index.html` → 点击铅笔图标编辑，或者重新上传覆盖
3. 提交更改后，Render 会**自动检测并重新部署**，1-2 分钟后新版本生效
4. 链接保持不变，无需重新分享

---

## 常见问题

**Q: Blueprint 里找不到我的仓库？**
A: 点击 New Blueprint 页面里的 "Configure account"，在 GitHub 授权页面勾选该仓库的访问权限。

**Q: 部署失败显示红色 Failed？**
A: 检查 `render.yaml` 是否和 `index.html` 在同一层目录下被上传，路径不能有子文件夹嵌套错误。

**Q: 网址访问很慢或第一次打不开？**
A: Render 免费版 Web Service 会在无人访问时休眠，但本工具用的是 **Static Site**（静态站点），不会休眠，一直在线。

**Q: 可以绑定自己的域名吗？**
A: 可以。进入服务页面 → Settings → Custom Domain，按提示添加 DNS 记录即可。

**Q: 想删除重新部署怎么办？**
A: 进入 Render 服务页面 → Settings → 滚动到底部 → Delete Service，然后重新走一遍 Blueprint 流程。

---

**按以上 3 步操作，10 分钟即可上线。** 🎉
