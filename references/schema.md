# Design DNA Schema（v0.1）

DNA JSON 的完整结构。两层：**核心层必填，效果层按需**。

## 顶层结构

```json
{
  "meta":      { ... },     // 元信息
  "core":      { ... },     // 核心层：8 个区块，必填
  "effects":   { ... },     // 效果层：7 个区块，按需
  "notes":     []           // 自由备注：冲突、推断、未确定项
}
```

---

## 1. `meta` — 元信息

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `name` | string | ✅ | 给这份 DNA 起个名字（如 "Notion-clean", "Cyberpunk-2077"） |
| `source` | string | ✅ | 参考来源描述（"notion.so", "本地截图 /tmp/x.png"） |
| `extracted_at` | string | ✅ | ISO 时间戳 |
| `version` | string | ✅ | DNA schema 版本（写 "0.1"） |

---

## 2. `core` — 核心层（8 个区块，全部必填）

### 2.1 `core.color` — 颜色

```json
"color": {
  "primary":    { "hex": "#3B82F6", "role": "CTA / 强调" },
  "secondary":  { "hex": "#6366F1", "role": "次要 CTA / 链接" },
  "accent":     { "hex": "#F59E0B", "role": "点缀 / 提示" },
  "neutral": {
    "scale": ["#FFFFFF", "#F9FAFB", "#E5E7EB", "#9CA3AF", "#4B5563", "#1F2937", "#111827"],
    "usage": "浅色背景→深色文字，灰阶 7 级"
  },
  "semantic": {
    "success": "#10B981",
    "warning": "#F59E0B",
    "error":   "#EF4444",
    "info":    "#3B82F6"
  },
  "surface": {
    "background": "#FFFFFF",
    "card":       "#F9FAFB",
    "elevated":   "#FFFFFF"
  },
  "contrast_strategy": "高对比 / 浅色层叠 / 深色铺底"
}
```

**提取要点**：
- `primary` 取出现面积最大或最显眼的颜色
- `accent` 通常是 CTA 按钮、链接、强调文字
- `neutral.scale` 必须从最浅到最深，至少 5 级
- `contrast_strategy` 三选一：`"high-contrast"` / `"subtle-layers"` / `"dark-dominant"`

### 2.2 `core.typography` — 字体

```json
"typography": {
  "font_families": {
    "heading": "'Inter', 'PingFang SC', sans-serif",
    "body":    "'Inter', 'PingFang SC', sans-serif",
    "mono":    "'JetBrains Mono', monospace"
  },
  "scale": {
    "display":  { "size": "48px", "weight": 700, "line_height": 1.2, "tracking": "-0.02em" },
    "h1":       { "size": "36px", "weight": 700, "line_height": 1.25 },
    "h2":       { "size": "28px", "weight": 600, "line_height": 1.3 },
    "h3":       { "size": "20px", "weight": 600, "line_height": 1.4 },
    "body":     { "size": "16px", "weight": 400, "line_height": 1.6 },
    "small":    { "size": "14px", "weight": 400, "line_height": 1.5 },
    "caption":  { "size": "12px", "weight": 400, "line_height": 1.4 }
  },
  "style_notes": "几何无衬线，中文用苹方兜底"
}
```

**提取要点**：
- 字体名是观察 + 推断：看到 `font-family: Inter` 直接读；纯图片就按几何/人文/衬线描述
- 字号用 px，5-7 级就够
- 中文项目必须配中文兜底（PingFang SC / Microsoft YaHei / Noto Sans SC）

### 2.3 `core.spacing` — 间距

```json
"spacing": {
  "base_unit": "4px",
  "scale":     ["4px", "8px", "12px", "16px", "24px", "32px", "48px", "64px"],
  "density":   "comfortable",     // "compact" | "comfortable" | "spacious"
  "section_rhythm": "章节间 64px，组件间 24px，元素间 8-16px"
}
```

**提取要点**：
- `base_unit` 大多是 4 或 8
- `scale` 取 4-8 级
- `density` 三选一，紧凑型项目密度大、留白少

### 2.4 `core.layout` — 布局

```json
"layout": {
  "max_width":      "1200px",
  "columns":        12,
  "gutter":         "24px",
  "breakpoints": {
    "sm": "640px",
    "md": "768px",
    "lg": "1024px",
    "xl": "1280px"
  },
  "alignment":      "center",      // "left" | "center" | "asymmetric"
  "grid_type":      "css-grid"     // "css-grid" | "flex" | "float"
}
```

### 2.5 `core.shape` — 形状

```json
"shape": {
  "border_radius": {
    "sm":  "4px",     // 标签、小按钮
    "md":  "8px",     // 按钮、输入框
    "lg":  "16px",    // 卡片
    "pill": "9999px"  // 胶囊按钮
  },
  "border": {
    "default": "1px solid #E5E7EB",
    "thick":   "2px solid #1F2937"
  },
  "divider": "1px solid #E5E7EB"
}
```

### 2.6 `core.elevation` — 阴影

```json
"elevation": {
  "levels": {
    "low":    "0 1px 2px rgba(0,0,0,0.05)",
    "medium": "0 4px 6px rgba(0,0,0,0.07), 0 2px 4px rgba(0,0,0,0.06)",
    "high":   "0 10px 15px rgba(0,0,0,0.1), 0 4px 6px rgba(0,0,0,0.05)"
  },
  "strategy": "soft",      // "none" | "soft" | "hard" | "layered"
  "depth_cues": "shadows"  // "shadows" | "color" | "blur" | "borders"
}
```

### 2.7 `core.motion` — 动效

```json
"motion": {
  "easing": {
    "default": "cubic-bezier(0.4, 0, 0.2, 1)",
    "ease_in":  "cubic-bezier(0.4, 0, 1, 1)",
    "ease_out": "cubic-bezier(0, 0, 0.2, 1)"
  },
  "duration": {
    "micro":  "150ms",   // hover / active
    "normal": "250ms",   // 状态变化
    "macro":  "400ms"    // 路由切换 / 弹层
  },
  "philosophy": "minimal-functional"  // "none" | "minimal-functional" | "playful-bouncy" | "cinematic"
}
```

### 2.8 `core.mood` — 整体风格情绪

```json
"mood": {
  "words":  ["clean", "professional", "trustworthy", "modern"],
  "genre":  "corporate-saas",     // "corporate-saas" | "indie-creative" | "luxury-editorial" | "neo-brutalist" | "playful-kid" | "minimal-editorial" | "cyberpunk" | "warm-friendly"
  "tone":   "友好专业",
  "avoid":  ["刺眼", "杂乱", "卡通化"]
}
```

**这一节最重要**——3-5 个形容词 + genre + 给用户的 1-2 句"避免什么"提示。

---

## 3. `effects` — 效果层（7 个区块，按需填）

> 全部可空 `{}` 或字段填 `null`。**没观察到就不要写**。

### 3.1 `effects.background`

```json
"background": {
  "type": "gradient-animation",  // "none" | "solid" | "gradient" | "gradient-animation" | "noise" | "video" | "pattern" | "mesh-gradient" | "particles"
  "description": "缓慢移动的彩色渐变",
  "params": {
    "colors": ["#FF006E", "#8338EC", "#3A86FF"],
    "speed":  "slow",
    "blend":  "screen"
  }
}
```

### 3.2 `effects.particles`

```json
"particles": {
  "enabled": true,
  "type":    "floating-dots",     // "floating-dots" | "confetti" | "snow" | "fireflies" | "connected-nodes" | "custom"
  "count":   50,
  "size":    "2-4px",
  "speed":   "slow",
  "interaction": "none"            // "none" | "mouse-repel" | "mouse-attract" | "click-burst"
}
```

### 3.3 `effects.three_d`

```json
"three_d": {
  "enabled":     true,
  "type":        "hero-model",     // "hero-model" | "scene-bg" | "text-extrude" | "abstract-geometry" | "product-viewer"
  "library":     "three.js",       // "three.js" | "babylon.js" | "model-viewer"
  "interaction": "mouse-orbit",
  "post":        ["bloom", "chromatic-aberration"]
}
```

### 3.4 `effects.scroll`

```json
"scroll": {
  "parallax":  { "enabled": true, "layers": 3 },
  "triggered": { "enabled": true, "type": "fade-up" },   // "fade-up" | "scale-in" | "clip-reveal" | "draw-svg" | "counter"
  "scrub":     { "enabled": false }
}
```

### 3.5 `effects.text`

```json
"text": {
  "type":   "split-letter",       // "none" | "split-letter" | "typewriter" | "glitch" | "gradient-fill" | "3d-extrude"
  "split":  "by-char",            // "by-char" | "by-word" | "by-line"
  "trigger": "on-scroll"          // "on-load" | "on-scroll" | "on-hover"
}
```

### 3.6 `effects.cursor`

```json
"cursor": {
  "enabled": true,
  "type":    "spotlight",         // "custom-cursor" | "magnetic-buttons" | "spotlight" | "trail"
  "size":    "300px",
  "blend":   "multiply"
}
```

### 3.7 `effects.glassmorphism`

```json
"glassmorphism": {
  "enabled":     true,
  "blur_radius": "16px",
  "transparency": 0.6,
  "border":      "1px solid rgba(255,255,255,0.2)",
  "shadow":      "0 8px 32px rgba(0,0,0,0.1)"
}
```

---

## 4. `notes` — 自由备注

```json
"notes": [
  "primary 颜色在 Hero 区用渐变变体 #3B82F6 → #6366F1",
  "截图 2 与截图 3 在间距上有冲突：以截图 2 为准（更密集），截图 3 用于大屏",
  "mood 'corporate-saas' 但又有 playful 倾向（来自插图），保留 dual nature"
]
```

**什么时候写 notes**：
- 字段填不了但要解释（"用户没提供 mobile 截图"）
- 多参考有冲突
- 推断而非观察

---

## 完整骨架

```json
{
  "meta": {
    "name": "ExampleName",
    "source": "example.com / 截图 /tmp/x.png",
    "extracted_at": "2026-06-29T12:00:00Z",
    "version": "0.1"
  },
  "core": {
    "color": { ... },
    "typography": { ... },
    "spacing": { ... },
    "layout": { ... },
    "shape": { ... },
    "elevation": { ... },
    "motion": { ... },
    "mood": { ... }
  },
  "effects": {
    "background": null,
    "particles": null,
    "three_d": null,
    "scroll": null,
    "text": null,
    "cursor": null,
    "glassmorphism": null
  },
  "notes": []
}
```
