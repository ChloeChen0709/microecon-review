# 微观经济学 期末复习

单文件静态网站，可直接部署到 GitHub Pages。

## 部署方法（GitHub Pages）
1. 在 GitHub 新建仓库，名字必须是 `<用户名>.github.io`（例如 chen.github.io）
2. 把本压缩包里的 `index.html` 上传到仓库根目录（不要放在子文件夹）
3. 到仓库 Settings > Pages，Source 选择 Deploy from a branch，Branch 选择 main，文件夹选 /(root)，保存
4. 等 1-2 分钟，访问 https://<用户名>.github.io/

## 注意
- 这是纯静态单文件网站，无后端，刷题进度、草稿保存在浏览器本地（localStorage），换设备不互通。
- 如需更新：重新导出覆盖 index.html，重新提交即可。
- 如在国内访问 GitHub Pages 不稳定，可改用 Gitee Pages / 国内静态托管，同样只需上传 index.html。
