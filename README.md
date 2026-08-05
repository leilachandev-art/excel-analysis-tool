# Excel 数据分析工具 - Render 部署包

本文件夹已包含部署到 Render 所需的全部文件，可直接推送到 GitHub 并连接 Render 部署。

## 文件说明

| 文件 | 作用 |
|------|------|
| `index.html` | 工具主文件（已重命名，Render 会自动识别为首页） |
| `render.yaml` | Render Blueprint 配置，Render 会自动读取并完成部署设置 |
| `.gitignore` | 忽略系统临时文件 |

## 部署步骤概览

详细图文步骤见同级目录下的《Render部署完整流程.md》。

简要流程：
1. 把本文件夹内容推送到一个新的 GitHub 仓库
2. 登录 Render → New → Blueprint → 选择该仓库
3. Render 自动读取 `render.yaml` 并完成部署
4. 几分钟后获得 `https://excel-analysis-tool.onrender.com` 链接

## 注意事项

- 所有数据处理都在访问者的本地浏览器完成，不会上传到服务器
- 更新工具：修改 `index.html` 后 `git push`，Render 会自动重新部署
