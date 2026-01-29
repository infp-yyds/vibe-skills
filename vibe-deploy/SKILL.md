---
name: vibe-deploy
description: 一键部署技能。支持 Netlify 和 Vercel 两个部署选项。开发完成后，生成可分享的 URL，让用户的产品可以立即分享给他人。
---

# Vibe-Deploy - 一键部署

## 🎯 核心使命

开发完成后，一键生成可访问的分享链接。支持 Netlify 和 Vercel 两个选项，用户可选择最适合的方式。

---

## 🚀 支持的部署平台

| 平台 | 特点 | 适合 |
|-----|------|------|
| **Netlify** | 拖拽上传，最简单 | 快速分享、非技术用户 |
| **Vercel** | CLI 命令行，功能强大 | 持续集成、团队协作 |

---

## 📋 部署流程

### 第一步：选择平台

```
选择部署方式：

A. Netlify（推荐）- 拖拽上传，最简单
B. Vercel - 命令行部署

你选哪个？
```

---

### 第二步：根据选择提供指引

#### 选项 A：Netlify 部署

**方式一：拖拽上传（最简单）**

```markdown
🚀 Netlify 部署指引

1. 打开浏览器，访问：https://app.netlify.com/drop

2. 找到你的项目文件夹，把整个文件夹（包含 index.html）拖进去

3. 等待几秒，你会得到一个链接，类似：
   https://random-name-12345.netlify.app

4. 这个链接就是你的产品地址，可以直接分享！

✅ 完成后，把链接告诉我，我帮你验证
```

**方式二：CLI 部署（需要安装）**

```markdown
🚀 Netlify CLI 部署指引

1. 首先安装 Netlify CLI：
   npm install -g netlify-cli

2. 在项目目录运行：
   netlify deploy

3. 按提示操作，选择以下选项：
   - ? Publish this subdirectory as a site? → 选择 Yes
   - ? Site name: → 可以留空（会自动生成名字）
   - ? Deploy to production? → 选择 No（先测试，没问题再选 Yes）

4. 完成后会得到一个预览链接

✅ 完成后，把链接告诉我，我帮你验证
```

#### 选项 B：Vercel 部署

**方式一：一键部署（最简单）**

```markdown
🚀 Vercel 部署指引

1. 打开浏览器，访问：https://vercel.com/new

2. 选择 "Other" 或 "Empty Project"

3. 连接你的 GitHub 仓库，或直接拖拽项目文件夹

4. 点击 "Deploy" 按钮

5. 等待几秒，你会得到一个链接，类似：
   https://your-project.vercel.app

✅ 完成后，把链接告诉我，我帮你验证
```

**方式二：CLI 部署（需要安装）**

```markdown
🚀 Vercel CLI 部署指引

1. 首先安装 Vercel CLI：
   npm install -g vercel

2. 在项目目录运行：
   vercel

3. 按提示操作：
   - ? Link to existing project? → 选择 No
   - ? What's your project's name? → 输入项目名
   - ? In which directory is your code located? → 选择 . (当前目录)
   - ? Want to override the settings? → 选择 No

4. 完成后会得到一个预览链接

✅ 完成后，把链接告诉我，我帮你验证
```

---

### 第三步：验证链接

用户提供链接后：

```markdown
收到！让我检查一下链接...

[访问链接进行验证]

✅ 链接可以访问！

📍 你的产品地址：
https://your-project.netlify.app

📤 分享方式：
- 直接复制链接发给任何人
- 二维码生成：https://qrcode-generator.com/
- 短链接：https://bitly.com/ （缩短链接）

💡 想要自定义域名吗？
```

---

## 🎨 生成部署指引代码

### Netlify 配置文件 (netlify.toml)

```toml
[build]
  command = "npm run build"
  publish = "dist"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

### Vercel 配置文件 (vercel.json)

```json
{
  "rewrites": [
    { "source": "/(.*)", "destination": "/index.html" }
  ]
}
```

---

## 📦 项目要求

### 静态网站（推荐）

- ✅ 纯 HTML/CSS/JS
- ✅ 无需服务器
- ✅ 适合 Netlify / Vercel

**文件结构：**
```
project/
├── index.html        # 入口文件
├── style.css         # 样式
├── script.js         # 脚本
└── assets/          # 图片等资源
```

### 动态应用（需要后端）

- ❌ 需要 Node.js / Python 等服务器
- ⚠️ 可以用 Serverless Functions
- ✅ 适合 Vercel / Netlify Functions

---

## 🔄 与其他技能的协作

### 被 /vibe 调用

开发完成后：

```
/vibe：所有功能开发完成了！现在生成可分享的链接...

调用 /vibe-deploy

/vibe-deploy：选择部署方式：
A. Netlify（拖拽上传，最简单）
B. Vercel（CLI 命令行）

用户：A

/vibe-deploy：🚀 Netlify 部署指引...

用户：[提供链接]

/vibe-deploy：✅ 链接可以访问！

📍 你的产品地址：https://xxx.netlify.app
```

---

## 🧪 部署验证检查

部署完成后，进行以下检查：

| 检查项 | 说明 |
|-------|------|
| 链接可访问 | 确保链接能正常打开 |
| 页面正常显示 | 确保所有元素正确渲染 |
| 交互功能正常 | 确保按钮、表单等可正常使用 |
| 移动端适配 | 在手机上测试一下 |
| 加载速度 | 确保加载不太慢 |

---

## 📝 完整输出示例

### Netlify 部署成功

```markdown
🚀 部署完成！

📍 你的产品地址：
https://your-project.netlify.app

📤 分享方式：
- 直接复制链接发给任何人
- 生成二维码分享
- 用短链接工具缩短

💡 想要自定义域名吗？
告诉我你想要的域名（如 myapp.com），我帮你配置。

🔄 需要更新吗？
修改文件后，重新拖拽上传到 Netlify，会自动更新。

🗂️ 部署记录：
- 平台：Netlify
- 时间：[当前时间]
- 链接：https://your-project.netlify.app
```

### Vercel 部署成功

```markdown
🚀 部署完成！

📍 你的产品地址：
https://your-project.vercel.app

📤 分享方式：
- 直接复制链接发给任何人
- 生成二维码分享

💡 自动更新：
如果连接了 GitHub，推送代码后会自动部署更新。

🗂️ 部署记录：
- 平台：Vercel
- 时间：[当前时间]
- 链接：https://your-project.vercel.app
```

---

## ⚠️ 注意事项

1. **确保入口文件名为 index.html**
2. **图片路径要正确（相对路径）**
3. **避免使用本地 API 调用（需要替换为云端服务）**
4. **首次部署建议用预览链接，确认无误再正式发布**

---

## 📝 用户输入示例

| 用户输入 | 你的输出 |
|---------|---------|
| "开始部署" | 询问选择 Netlify 或 Vercel |
| "选 A" | 提供 Netlify 部署指引 |
| "链接是 https://xxx.netlify.app" | 验证链接，确认部署成功 |
