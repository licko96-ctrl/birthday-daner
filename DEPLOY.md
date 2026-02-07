# 用 GitHub Pages 发布临时公网链接（安全、HTTPS）

GitHub 提供 **GitHub Pages**，可免费把本仓库发布成 **HTTPS 公网网址**，适合临时分享给蛋儿。

## 安全说明

- 页面通过 **HTTPS** 访问，传输加密。
- 页面为纯静态（HTML/CSS/JS），无后端、无登录，不收集数据。
- **不要**在代码或仓库里放任何密码、API Key、真实手机号等。
- 需要“临时”时：生日过后在仓库里**关闭 Pages** 或**删除仓库**，链接即失效。

---

## 操作步骤

### 1. 在 GitHub 上新建仓库

1. 打开 [github.com/new](https://github.com/new)
2. **Repository name** 建议：`birthday-daner`（或任意名称，如 `happy-bday-2025`）
3. 选 **Public**
4. **不要**勾选 “Add a README file”（本地已有文件）
5. 点 **Create repository**

### 2. 在本地用 Git 推上去

在终端进入本目录（`birthday-daner`），执行：

```bash
cd /Users/biodigital-0/workspace/cc_test/birthday-daner

# 若尚未初始化
git init
git add index.html README.md .nojekyll
git commit -m "birthday page for 蛋儿"

# 替换成你自己的 GitHub 用户名和上一步的仓库名
git branch -M main
git remote add origin https://github.com/你的用户名/birthday-daner.git
git push -u origin main
```

（若已配置 SSH，可把 `https://github.com/...` 换成 `git@github.com:你的用户名/birthday-daner.git`）

### 3. 开启 GitHub Pages

1. 在该仓库页面点 **Settings** → 左侧 **Pages**
2. **Source** 选 **Deploy from a branch**
3. **Branch** 选 `main`，目录选 **/ (root)**，点 **Save**
4. 等 1～2 分钟，刷新 Pages 设置页，顶部会显示：

   **Your site is live at https://你的用户名.github.io/birthday-daner/**

把该链接发给蛋儿即可在公网访问（HTTPS，安全）。

### 4. 之后想关闭“临时链接”

- **关闭 Pages**：Settings → Pages → 把 Source 改为 “None” 并 Save，网址会失效。
- **彻底删除**：Settings → 最下方 “Delete this repository”，删除后链接也会失效。

---

## 可选：仓库名不显眼

若希望链接不易被搜到，建仓时可用难猜的名字，例如：  
`bday-d7f2`、`happy-2025-x9k2` 等。  
链接会变成：`https://你的用户名.github.io/bday-d7f2/`。  
不分享链接的人无法通过搜索轻易找到。
