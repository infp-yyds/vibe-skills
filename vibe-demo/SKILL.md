---
name: vibe-demo
description: 可视化点菜技能。不要给用户文字列表，而是生成真实的可交互 HTML 预览文件，让用户打开浏览器查看，像点菜一样选择。支持风格、交互、标题、按钮等多种类型的预览。
---

# Vibe-Demo - 可视化点菜

## 🎯 核心使命

生成真实的可交互 HTML 预览文件，让用户打开浏览器查看效果，像点菜一样选择。不要文字描述，要真正的网页！

---

## 📂 文件存放位置

所有预览文件存放在项目根目录的 `temp/` 文件夹：

```
[项目根目录]/
└── temp/
    ├── option_A.html
    ├── option_B.html
    └── option_C.html
```

---

## 🎨 支持的预览类型

### 一、风格选项 (Style)

| 选项 | 风格 | 视觉特征 |
|-----|------|---------|
| A | 极简 | 大留白、黑白灰、细线边框、无装饰 |
| B | 赛博 | 霓虹色、网格背景、发光效果、故障风 |
| C | 温暖 | 莫兰迪色系、圆角卡片、柔和阴影、温馨氛围 |
| D | 复古 | 像素风、琥珀色、噪点纹理、CRT 效果 |

### 二、标题样式 (Title)

| 选项 | 样式 | 视觉特征 |
|-----|------|---------|
| A | 现代黑体 | 无衬线、加粗、大字号 |
| B | 手写风 | 圆润、倾斜、有温度 |
| C | 霓虹发光 | 赛博风格、光晕效果 |
| D | 渐变色 | 从左到右颜色渐变 |

### 三、按钮样式 (Button)

| 选项 | 样式 | 视觉特征 |
|-----|------|---------|
| A | 扁平纯色 | 纯色背景、无阴影 |
| B | 毛玻璃卡片 | 半透明、模糊背景、圆角 |
| C | 渐变流光 | 渐变背景、流光动画 |
| D | 轮廓按钮 | 透明背景、彩色边框 |

### 四、交互效果 (Interaction)

| 选项 | 效果 | 视觉特征 |
|-----|------|---------|
| A | 卡片入场 | 从下往上淡入、带缩放 |
| B | 鼠标悬停 | 元素放大、阴影加深 |
| C | 流沙跟随 | 粒子跟随鼠标移动 |
| D | 弹性点击 | 点击时有弹簧效果 |

---

## 🔨 生成预览文件

### 根据类型生成对应 HTML

当 /vibe 调用本技能时，参数会说明需要生成的类型。

**示例：风格选项**

生成 3 个 HTML 文件，每个展示不同的风格：

```
option_A.html → 极简风格示例页面
option_B.html → 赛博风格示例页面
option_C.html → 温暖风格示例页面
```

### HTML 文件内容要求

每个 HTML 文件必须是：
- ✅ **完全独立的**（可以在浏览器直接打开）
- ✅ **可交互的**（按钮能点、元素能动）
- ✅ **真实的**（不是截图或 mockup）
- ✅ **有代表性的**（展示该风格的核心特征）

---

## 📋 输出格式

### 标准输出模板

```markdown
已生成 3 个预览文件：

📂 temp/option_A.html
📂 temp/option_B.html
📂 temp/option_C.html

请在浏览器中打开查看效果，然后告诉我你选哪个？

（提示：直接双击文件即可在浏览器打开）
```

---

## 🧪 预览文件示例代码

### 示例 1：极简风格 (option_A.html)

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>极简风格</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background: #FAFAFA;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      padding: 40px;
    }
    .card {
      background: #FFFFFF;
      border-radius: 8px;
      border: 1px solid #E0E0E0;
      padding: 40px;
      max-width: 400px;
    }
    h1 {
      font-size: 32px;
      color: #000000;
      margin-bottom: 20px;
      font-weight: 600;
    }
    p {
      color: #666666;
      line-height: 1.6;
      margin-bottom: 30px;
    }
    .button {
      background: #000000;
      color: #FFFFFF;
      border: none;
      padding: 12px 24px;
      font-size: 16px;
      cursor: pointer;
      transition: opacity 0.2s;
    }
    .button:hover {
      opacity: 0.8;
    }
  </style>
</head>
<body>
  <div class="card">
    <h1>极简风格</h1>
    <p>留白是呼吸的空间。少即是多，每个元素都有它的存在理由。</p>
    <button class="button">了解更多</button>
  </div>
</body>
</html>
```

### 示例 2：赛博风格 (option_B.html)

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>赛博风格</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      font-family: "Courier New", monospace;
      background: #0A0A0A;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      padding: 40px;
      background-image:
        linear-gradient(rgba(0, 240, 255, 0.05) 1px, transparent 1px),
        linear-gradient(90deg, rgba(0, 240, 255, 0.05) 1px, transparent 1px);
      background-size: 30px 30px;
    }
    .card {
      background: rgba(0, 240, 255, 0.1);
      border-radius: 4px;
      border: 1px solid #00F0FF;
      padding: 40px;
      max-width: 400px;
      box-shadow: 0 0 20px rgba(0, 240, 255, 0.3);
    }
    h1 {
      font-size: 32px;
      color: #00F0FF;
      margin-bottom: 20px;
      text-shadow: 0 0 10px rgba(0, 240, 255, 0.8);
    }
    p {
      color: #CCCCCC;
      line-height: 1.6;
      margin-bottom: 30px;
    }
    .button {
      background: linear-gradient(90deg, #FF00FF, #00FFFF);
      color: #000000;
      border: none;
      padding: 12px 24px;
      font-size: 16px;
      font-weight: bold;
      cursor: pointer;
      box-shadow: 0 0 15px rgba(255, 0, 255, 0.5);
      transition: transform 0.2s, box-shadow 0.2s;
    }
    .button:hover {
      transform: scale(1.05);
      box-shadow: 0 0 25px rgba(255, 0, 255, 0.8);
    }
  </style>
</head>
<body>
  <div class="card">
    <h1>赛博风格</h1>
    <p>霓虹、网格、发光。在数字的世界里，一切皆有可能。</p>
    <button class="button">进入系统</button>
  </div>
</body>
</html>
```

### 示例 3：温暖风格 (option_C.html)

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>温暖风格</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background: #FFF8F0;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      padding: 40px;
    }
    .card {
      background: #FFFFFF;
      border-radius: 24px;
      padding: 40px;
      max-width: 400px;
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.06);
    }
    h1 {
      font-size: 32px;
      color: #D4A574;
      margin-bottom: 20px;
      font-weight: 500;
    }
    p {
      color: #8B7355;
      line-height: 1.8;
      margin-bottom: 30px;
    }
    .button {
      background: #D4A574;
      color: #FFFFFF;
      border: none;
      padding: 14px 28px;
      font-size: 16px;
      border-radius: 12px;
      cursor: pointer;
      transition: transform 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    }
    .button:hover {
      transform: scale(1.05);
    }
  </style>
</head>
<body>
  <div class="card">
    <h1>温暖风格</h1>
    <p>莫兰迪色系、圆润的线条、柔和的阴影。像一杯热茶，温暖而舒适。</p>
    <button class="button">继续</button>
  </div>
</body>
</html>
```

---

## 🔄 与其他技能的协作

### 被 /vibe 调用

当用户说"风格要酷一点"时：

```
用户："风格要酷一点"

/vibe：调用 /vibe-demo 风格选项

/vibe-demo：生成 3 个预览文件
📂 temp/option_A.html
📂 temp/option_B.html
📂 temp/option_C.html

用户：（打开浏览器）我选 B

/vibe：已记录，使用赛博风格
```

---

## ⚠️ 核心原则

1. **一定要生成真实可交互的 HTML 文件！**
2. **文件一定要能直接在浏览器打开！**
3. **每个选项都要有代表性差异！**
4. **不要用截图或 mockup！**

---

## 📝 用户输入示例

| 用户输入 | 你的输出 |
|---------|---------|
| "风格要酷一点" | 生成 3 个风格预览 HTML |
| "标题要好看" | 生成 3 个标题样式预览 |
| "按钮要有特效" | 生成 3 个按钮样式预览 |
| "有弹性的交互" | 生成 3 个交互效果预览 |
