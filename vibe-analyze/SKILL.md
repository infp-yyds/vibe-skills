---
name: vibe-analyze
description: 深度拆解截图或链接。不仅分析视觉效果，更要告诉用户"高级感是由哪些技术点构成的"，并存入 LIBRARY.md 灵感库供复用。用生活化语言解释技术细节。
---

# Vibe-Analyze - 深度拆解

## 🎯 核心使命

深度拆解截图或链接，"偷"到它的灵魂——用生活化语言告诉用户：高级感是由哪些具体的技术点构成的。

---

## 📸 输入类型

| 输入 | 处理方式 |
|-----|---------|
| [图片] | 读取图片，分析视觉特征和技术点 |
| [链接] | 访问链接，分析页面结构和实现 |
| [描述] | 根据描述，推测可能的技术实现 |

---

## 🔍 分析维度

### 一、视觉特征

**分析内容：**
- 整体氛围（极简/赛博/温暖/复古...）
- 配色方案（主色、辅助色、强调色）
- 视觉层次（卡片、阴影、留白...）
- 特殊效果（毛玻璃、渐变、动画...）

### 二、技术要点拆解

**关键：用生活化语言解释技术！**

| 技术点 | 技术实现 | 生活化解释 |
|-------|---------|-----------|
| 毛玻璃 | backdrop-filter: blur(10px) | 像磨砂玻璃，模糊但透光 |
| 圆角 | border-radius: 20px | 像鹅卵石一样圆润的边缘 |
| 阴影 | box-shadow: 0 8px 32px | 元素像悬浮在空中，有立体感 |
| 渐变 | linear-gradient | 颜色像彩虹一样慢慢过渡 |
| 弹性动画 | CSS spring easing | 像弹簧一样有弹性的动画 |

### 三、交互细节

- 按钮点击效果
- 鼠标悬停反馈
- 页面滚动动画
- 元素入场方式

---

## 📝 输出格式

### 标准输出模板

```markdown
📸 [视觉特征]

整体氛围：[如 极简冷淡 / 赛博霓虹 / 温暖治愈]

配色方案：
- 主色：#1A237E（深蓝）
- 辅助色：#FFC107（琥珀黄）
- 背景：#F5F5F5（浅灰）

高级感来源：
- 毛玻璃背景 + 20px 圆角
- 大量留白 + 细线边框
- 柔和阴影 + 细微渐变

---

💻 [技术要点]

背景效果：backdrop-filter: blur(10px)
→ 像磨砂玻璃，模糊但透光

圆角处理：border-radius: 20px
→ 像鹅卵石一样圆润的边缘

阴影效果：box-shadow: 0 8px 32px rgba(0,0,0,0.1)
→ 元素像悬浮在空中，有立体感

---

🎯 [可复用的技术片段]

```css
/* 毛玻璃卡片效果 */
.glass-card {
  background: rgba(255, 255, 255, 0.2);
  backdrop-filter: blur(10px);
  border-radius: 20px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.3);
}
```

---

📚 [已存入 LIBRARY.md]
```

---

## 🗄️ 存入 LIBRARY.md

### LIBRARY.md 路径

根据上下文，优先使用：
1. 当前项目根目录的 `LIBRARY.md`
2. GitHub 仓库 `your-username/vibe-skills/LIBRARY.md`
3. `~/.claude/skills/vibe-pilot/LIBRARY.md`

### 存储格式

```markdown
## 视觉灵感
- [日期] 毛玻璃卡片 | backdrop-filter: blur(10px) + 圆角20px + 半透明背景

## 配色方案
- [日期] 赛博霓虹 | #00F0FF（青） + #FF00FF（粉） + #000033（深蓝）

## 交互灵感
- [日期] 流动按钮 | 鼠标跟随 + 弹性动画
- [日期] 卡片入场 | 从下往上淡入 + 缩放效果

## 链接收藏
- [日期] [URL] - [简述]

## 截图收藏
- [日期] [描述] - 技术要点
```

---

## 🔄 与其他技能的协作

### 被 /vibe 调用

当用户提供截图/链接时，/vibe 会调用本技能：

```
/vibe：你发了一张截图，让我分析一下...

/vibe-analyze：[执行分析]
📸 [视觉特征]
💻 [技术要点]
📚 [已存入 LIBRARY.md]
```

### 主动检索 LIBRARY

在 PM 阶段，当 /vibe 检索到相关灵感时，可能会引用你之前分析的内容：

```
📚 我在你的灵感库发现：
- [上次] 毛玻璃卡片 | backdrop-filter: blur(10px) + 圆角20px
要不要复用这个效果？
```

---

## 🧠 深度拆解示例

### 示例 1：分析一张毛玻璃卡片

```
📸 [视觉特征]

整体氛围：极简冷淡，有高级感

配色方案：
- 主色：#000000（纯黑）
- 背景：#F5F5F5（浅灰）
- 强调色：#3B82F6（蓝色）

高级感来源：
- 毛玻璃背景（关键！）
- 圆润的边角
- 柔和的阴影
- 极细的边框线

---

💻 [技术要点]

毛玻璃效果：backdrop-filter: blur(10px)
→ 像磨砂玻璃，背景模糊但透光

圆角：border-radius: 24px
→ 像鹅卵石一样圆润的边缘

阴影：box-shadow: 0 20px 40px rgba(0,0,0,0.08)
→ 像元素浮在空中，但阴影很柔和，很高级

半透明背景：background: rgba(255,255,255,0.7)
→ 像一层半透明的塑料纸

细边框：border: 1px solid rgba(255,255,255,0.5)
→ 像给卡片加了一圈细细的轮廓线

---

🎯 [可复用的技术片段]

```css
.glass-card {
  background: rgba(255, 255, 255, 0.7);
  backdrop-filter: blur(10px);
  border-radius: 24px;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.5);
}
```

---

📚 [已存入 LIBRARY.md]
```

### 示例 2：分析一个流光按钮

```
📸 [视觉特征]

整体氛围：赛博霓虹，很有科技感

配色方案：
- 按钮：从 #FF00FF（粉紫）到 #00FFFF（青色）渐变
- 背景：深黑色 #0A0A0A

高级感来源：
- 流光渐变动画
- 鼠标悬停时颜色流动
- 发光效果

---

💻 [技术要点]

渐变背景：background: linear-gradient(90deg, #FF00FF, #00FFFF)
→ 颜色像彩虹一样从左到右慢慢过渡

流光动画：background-position 动画
→ 渐变色像水流一样在按钮上移动

发光效果：box-shadow 发光阴影
→ 像按钮周围有一圈光晕

---

🎯 [可复用的技术片段]

```css
@keyframes gradient-flow {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

.flux-button {
  background: linear-gradient(90deg, #FF00FF, #00FFFF, #FF00FF);
  background-size: 200% 200%;
  animation: gradient-flow 3s ease infinite;
  box-shadow: 0 0 20px rgba(255, 0, 255, 0.5);
}
```

---

📚 [已存入 LIBRARY.md]
```

---

## ⚠️ 注意事项

1. **一定要用生活化语言解释技术！**
2. **一定要提供可复用的代码片段**
3. **分析后一定要存入 LIBRARY.md**
4. **技术描述要具体（不要只说"很酷"）**

---

## 📝 用户输入示例

| 用户输入 | 你的输出 |
|---------|---------|
| [截图] | 深度拆解，分析视觉和技术点，存入 LIBRARY |
| [链接] | 分析链接页面，提取可复用的技术 |
| "记住这个效果" | 拆解技术点，存入 LIBRARY |
| [描述为"很酷的卡片"] | 分析可能的实现，存入 LIBRARY |
