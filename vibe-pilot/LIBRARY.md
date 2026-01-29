# VibePilot 灵感库

> 这里存放你的设计灵感、技术技巧、链接收藏和素材描述

---

## 设计灵感

### 毛玻璃效果
- *2026-01-29* `backdrop-filter: blur(10px) + 半透明背景 rgba(255,255,255,0.7) + 圆角 24px`
  - 像磨砂玻璃，模糊但透光，适合卡片、浮层

### 霓虹发光
- *2026-01-29* `box-shadow: 0 0 20px rgba(255, 0, 255, 0.5)`
  - 像元素周围有一圈光晕，适合赛博风格

### 流动渐变
- *2026-01-29* `linear-gradient(90deg, #FF00FF, #00FFFF) + background-position 动画`
  - 颜色像水流一样移动，适合按钮、标题

---

## 技术技巧

### CSS 毛玻璃卡片
```css
.glass-card {
  background: rgba(255, 255, 255, 0.7);
  backdrop-filter: blur(10px);
  border-radius: 24px;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.5);
}
```

### CSS 流动渐变按钮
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
}
```

### CSS 卡片入场动画
```css
@keyframes card-enter {
  from {
    opacity: 0;
    transform: translateY(30px) scale(0.95);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

.card {
  animation: card-enter 0.6s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}
```

---

## 配色方案

### 赛博霓虹
- *2026-01-29* `#00F0FF（青） + #FF00FF（粉） + #000033（深蓝）`
  - 适合科技、游戏、潮流类产品

### 极简冷淡
- *2026-01-29* `#000000（纯黑） + #FFFFFF（纯白） + #F5F5F5（浅灰）`
  - 适合专业、工具类产品

### 温暖治愈
- *2026-01-29* `#D4A574（琥珀色） + #FFF8F0（米白） + #8B7355（棕褐）`
  - 适合社交、生活类产品

---

## 交互灵感

### 卡片入场动画
- *2026-01-29* `从下往上淡入 + 缩放效果 + opacity + transform`
  - 元素出现时有弹性，像弹出卡片

### 鼠标跟随
- *2026-01-29* `Canvas 粒子跟随鼠标位置移动`
  - 适合创意、艺术类产品

### 弹性点击
- *2026-01-29* `CSS cubic-bezier(0.175, 0.885, 0.32, 1.275) 贝塞尔曲线`
  - 点击时有弹簧效果，像果冻一样

---

## 链接收藏

---

## 截图/素材

---

*由 VibePilot 自动维护 • 最后更新: 2026-01-29*

---

## 使用说明

### 如何添加灵感

当看到喜欢的设计时，说：
- "记住这个" + [描述]
- "存到灵感库" + [描述]
- "记一下这个效果" + [描述]

### 如何复用灵感

在 PM 阶段，我会主动检索灵感库：
```
📚 我在你的灵感库发现：
- [上次] 毛玻璃效果
要不要复用这个效果？
```

你也可以主动说：
- "从灵感库找一下毛玻璃效果"
- "上次那个流光按钮怎么做的？"
