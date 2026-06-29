# Generation Guide — DNA → HTML

拿到完整 DNA 后，生成自包含 HTML 的规则。

## 总目标

**单个 .html 文件，inline CSS + JS，能双击在浏览器打开就用。**

## 优先级

生成时按这个顺序做决定（前面的定了 80% 的视觉）：

1. **color + typography** — 80% 的视觉
2. **spacing + layout** — 结构节奏
3. **shape + elevation** — 表面处理
4. **mood** — 主观决定（语气、留白、对比）
5. **effects** — 特殊渲染（最贵的最后做）

---

## 1. 把 DNA 映射成 CSS 变量

在 `:root` 里输出全部 token：

```css
:root {
  /* color */
  --color-primary:   #{core.color.primary.hex};
  --color-secondary: #{core.color.secondary.hex};
  --color-accent:    #{core.color.accent.hex};
  --color-bg:        #{core.color.surface.background};
  --color-card:      #{core.color.surface.card};
  --color-text:      #{core.color.neutral.scale[5] or scale[6]};
  --color-text-soft: #{core.color.neutral.scale[3] or scale[4]};
  --color-border:    #{core.color.neutral.scale[2]};
  --color-success:   #{core.color.semantic.success};
  --color-warning:   #{core.color.semantic.warning};
  --color-error:     #{core.color.semantic.error};
  --color-info:      #{core.color.semantic.info};

  /* typography */
  --font-heading: #{core.typography.font_families.heading};
  --font-body:    #{core.typography.font_families.body};
  --font-mono:    #{core.typography.font_families.mono};

  --fs-display: #{core.typography.scale.display.size};
  --fs-h1:      #{core.typography.scale.h1.size};
  --fs-h2:      #{core.typography.scale.h2.size};
  --fs-h3:      #{core.typography.scale.h3.size};
  --fs-body:    #{core.typography.scale.body.size};
  --fs-small:   #{core.typography.scale.small.size};
  --fs-caption: #{core.typography.scale.caption.size};

  /* spacing */
  --space-1: #{core.spacing.scale[0]};
  --space-2: #{core.spacing.scale[1]};
  --space-3: #{core.spacing.scale[2]};
  --space-4: #{core.spacing.scale[3]};
  --space-5: #{core.spacing.scale[4]};
  --space-6: #{core.spacing.scale[5]};
  --space-7: #{core.spacing.scale[6]};
  --space-8: #{core.spacing.scale[7]};

  /* shape */
  --radius-sm:   #{core.shape.border_radius.sm};
  --radius-md:   #{core.shape.border_radius.md};
  --radius-lg:   #{core.shape.border_radius.lg};
  --radius-pill: #{core.shape.border_radius.pill};

  /* elevation */
  --shadow-low:    #{core.elevation.levels.low};
  --shadow-medium: #{core.elevation.levels.medium};
  --shadow-high:   #{core.elevation.levels.high};

  /* motion */
  --ease-default: #{core.motion.easing.default};
  --ease-in:      #{core.motion.easing.ease_in};
  --ease-out:     #{core.motion.easing.ease_out};
  --dur-micro:  #{core.motion.duration.micro};
  --dur-normal: #{core.motion.duration.normal};
  --dur-macro:  #{core.motion.duration.macro};

  /* layout */
  --max-width: #{core.layout.max_width};
  --gutter:    #{core.layout.gutter};
}
```

## 2. 基础重置

```css
* { box-sizing: border-box; margin: 0; padding: 0; }
html { font-size: 16px; -webkit-font-smoothing: antialiased; }
body {
  font-family: var(--font-body);
  font-size: var(--fs-body);
  line-height: 1.6;
  color: var(--color-text);
  background: var(--color-bg);
}
h1, h2, h3, h4, h5, h6 { font-family: var(--font-heading); line-height: 1.25; }
a { color: var(--color-primary); text-decoration: none; }
img, video { max-width: 100%; height: auto; display: block; }
```

## 3. 排版组件

### 标题层级

```css
h1 { font-size: var(--fs-h1); font-weight: 700; }
h2 { font-size: var(--fs-h2); font-weight: 600; }
h3 { font-size: var(--fs-h3); font-weight: 600; }
.display { font-size: var(--fs-display); font-weight: 700; line-height: 1.2; }
```

### 容器 / 栅格

```css
.container {
  max-width: var(--max-width);
  margin: 0 auto;
  padding: 0 var(--gutter);
}
.grid {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  gap: var(--gutter);
}
```

### 按钮

```css
.btn {
  display: inline-flex;
  align-items: center;
  padding: var(--space-3) var(--space-5);
  border-radius: var(--radius-md);
  font-weight: 600;
  transition: all var(--dur-micro) var(--ease-default);
  cursor: pointer;
  border: none;
}
.btn-primary { background: var(--color-primary); color: white; }
.btn-primary:hover { transform: translateY(-1px); box-shadow: var(--shadow-medium); }
.btn-ghost { background: transparent; color: var(--color-text); border: 1px solid var(--color-border); }
```

### 卡片

```css
.card {
  background: var(--color-card);
  border-radius: var(--radius-lg);
  padding: var(--space-6);
  box-shadow: var(--shadow-low);
  transition: box-shadow var(--dur-normal) var(--ease-default);
}
.card:hover { box-shadow: var(--shadow-medium); }
```

## 4. 效果层实现

### 4.1 背景渐变动画

```css
@keyframes gradient-shift {
  0%   { background-position: 0% 50%; }
  50%  { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}
.animated-gradient {
  background: linear-gradient(-45deg, #ff6b6b, #4ecdc4, #45b7d1, #f7b731);
  background-size: 400% 400%;
  animation: gradient-shift 15s ease infinite;
}
```

### 4.2 粒子（轻量级用 Canvas 2D）

```html
<canvas id="particles" style="position: fixed; top: 0; left: 0; pointer-events: none; z-index: -1;"></canvas>
<script>
const canvas = document.getElementById('particles');
const ctx = canvas.getContext('2d');
let w, h;
function resize() { w = canvas.width = innerWidth; h = canvas.height = innerHeight; }
addEventListener('resize', resize); resize();

const particles = Array.from({length: 50}, () => ({
  x: Math.random() * w,
  y: Math.random() * h,
  vx: (Math.random() - 0.5) * 0.5,
  vy: (Math.random() - 0.5) * 0.5,
  r: Math.random() * 2 + 1
}));

function loop() {
  ctx.clearRect(0, 0, w, h);
  particles.forEach(p => {
    p.x += p.vx; p.y += p.vy;
    if (p.x < 0 || p.x > w) p.vx *= -1;
    if (p.y < 0 || p.y > h) p.vy *= -1;
    ctx.beginPath();
    ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
    ctx.fillStyle = 'rgba(255,255,255,0.5)';
    ctx.fill();
  });
  requestAnimationFrame(loop);
}
loop();
</script>
```

### 4.3 3D 元素（用 three.js，从 CDN）

```html
<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js"
  }
}
</script>
<script type="module">
import * as THREE from 'three';
// 你的 3D 场景代码
</script>
```

### 4.4 滚动触发动画

```js
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
    }
  });
}, { threshold: 0.1 });

document.querySelectorAll('.animate-on-scroll').forEach(el => {
  observer.observe(el);
});
```

```css
.animate-on-scroll {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 0.6s var(--ease-out), transform 0.6s var(--ease-out);
}
.animate-on-scroll.visible {
  opacity: 1;
  transform: translateY(0);
}
```

### 4.5 文字特效（split-letter）

```js
function splitText(element) {
  const text = element.textContent;
  element.textContent = '';
  [...text].forEach((char, i) => {
    const span = document.createElement('span');
    span.textContent = char;
    span.style.display = 'inline-block';
    span.style.animationDelay = `${i * 50}ms`;
    span.classList.add('letter');
    element.appendChild(span);
  });
}
```

```css
.letter {
  opacity: 0;
  transform: translateY(20px);
  animation: letter-in 0.6s var(--ease-out) forwards;
}
@keyframes letter-in {
  to { opacity: 1; transform: translateY(0); }
}
```

### 4.6 Cursor 特效

```css
.custom-cursor {
  position: fixed;
  width: 20px; height: 20px;
  border: 2px solid var(--color-primary);
  border-radius: 50%;
  pointer-events: none;
  transform: translate(-50%, -50%);
  transition: width 0.2s, height 0.2s;
  z-index: 9999;
}
.custom-cursor.hover { width: 40px; height: 40px; }
```

### 4.7 Glassmorphism

```css
.glass {
  background: rgba(255, 255, 255, 0.6);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  border-radius: var(--radius-lg);
}
```

---

## 5. 性能与回退

### 必加的 fallback

```js
// 检测低性能设备 / 减少动效偏好
const prefersReduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
const isLowEnd = navigator.hardwareConcurrency <= 2;

if (prefersReduced || isLowEnd) {
  // 禁用效果层：粒子、3D、scroll animation
  document.documentElement.classList.add('reduced-motion');
}
```

```css
.reduced-motion *, .reduced-motion *::before, .reduced-motion *::after {
  animation-duration: 0.01ms !important;
  transition-duration: 0.01ms !important;
}
```

### 必加的 `prefers-color-scheme` 处理（如果效果层依赖深色）

如果效果层（粒子/3D 背景）是深色设计，记得：

```css
@media (prefers-color-scheme: light) {
  /* 浅色模式下的效果层覆盖 */
}
```

---

## 6. 自检清单

提交 HTML 前过一遍：

- [ ] 8 个核心区块对应的 CSS 变量都生成了
- [ ] 字体用了 var(--font-body/heading/mono)
- [ ] 颜色全部走 CSS 变量，没有硬编码
- [ ] 间距全部走 var(--space-N)
- [ ] 圆角走 var(--radius-*)
- [ ] 阴影走 var(--shadow-*)
- [ ] 动效走 var(--dur-*, --ease-*)
- [ ] 至少包含一个 layout container（max-width + auto margin）
- [ ] 正文行高 1.5-1.7
- [ ] 颜色对比度 ≥ 4.5:1
- [ ] 移动端基本可用（meta viewport + 响应式）
- [ ] 效果层有 fallback
- [ ] 大型库走 jsdelivr CDN 固定版本号
- [ ] 单文件交付，CSS/JS 全部 inline

---

## 7. 模板骨架（极简版）

最小可交付的 HTML 结构：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Your Title</title>
  <style>
    :root { /* CSS 变量 */ }
    /* reset + 组件样式 */
  </style>
</head>
<body>
  <header class="container">
    <h1>Your Title</h1>
  </header>
  <main class="container">
    <!-- 你的内容 -->
  </main>
  <footer class="container">
    <p>© 2026</p>
  </footer>
  <script>
    // 交互逻辑
  </script>
</body>
</html>
```

写完用浏览器打开看一眼再交付。
