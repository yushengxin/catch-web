# Examples

用 catch-web 生成的示例。两个：

## 📁 文件结构

| 目录 | 来源 | 风格 | 用途 |
|------|------|------|------|
| `example-cyberpunk/` | 模式化设计（演示用） | 深色赛博朋克 | 演示 schema 的所有字段 + 效果层全开 |
| `editorial-verite/` | **真实网站提取**（voyeurverite.com） | 米色编辑风 | 端到端验证：URL → DNA → HTML 完整链路 |

---

## 🌐 `editorial-verite/`（推荐先看这个）

**端到端验证产物**——从 https://www.voyeurverite.com/ 提取的 DNA + 迁移到新内容的 HTML。

| 文件 | 说明 |
|------|------|
| `dna.json` | 从 voyeurverite.com 抓的 HTML 里提取的 Design DNA（5.2 KB） |
| `output.html` | 用这份 DNA + 原创内容"Atelier Nord"生成的 HTML（11.8 KB） |

**怎么用：**

```bash
# 在浏览器打开
open examples/editorial-verite/output.html
```

**它证明了什么：**
- ✅ Phase 1 Extract：URL → DNA（颜色/字体/间距/动效 8 个核心区块 + 效果层 3 个）
- ✅ Phase 2 Generate：DNA + 完全无关内容（"Atelier Nord"虚构工作室）→ 风格保持一致
- ✅ DNA 迁移性：内容主题换了，视觉风格完整保留
- ✅ 零依赖单文件输出（12 KB）

**DNA 来源：**
- 抓取 https://www.voyeurverite.com/ 的 HTML + Webflow 共享 CSS（106 KB + 124 KB）
- 提取颜色频次、字体、字号、圆角、阴影、缓动、断点
- 没看到的效果层（3D/粒子/光标）写 `null`，不编造

---

## 🟣 `example-cyberpunk/`（模式化示例）

**演示用 DNA**——基于"赛博朋克"风格模式化的虚构设计语言，用来展示 schema 完整结构。

| 文件 | 说明 |
|------|------|
| `example-cyberpunk-dna.json` | 完整示例 DNA（4.8 KB） |
| `example-cyberpunk.html` | 用这份 DNA 生成的演示 HTML（11.2 KB） |

**怎么用：**

```bash
open examples/example-cyberpunk.html
```

**它演示了什么：**
- ✅ schema 的所有字段（核心层 8 区块 + 效果层 5 个 enabled + 2 个 null）
- ✅ 效果层全开的视觉效果（粒子 + 渐变 + 毛玻璃 + 故障 + 自定义光标）
- ✅ `prefers-reduced-motion` 回退

---

## ⚠️ 关于两个 example 的关系

| 维度 | editorial-verite | example-cyberpunk |
|------|------------------|-------------------|
| 来源 | 真实网站 | 模式化虚构 |
| 完整性 | 真实提取（效果层大多 null） | 完整填充（演示 schema） |
| 风格可信度 | 高（来自真实设计） | 中（教学样例） |
| 视觉效果 | 简洁克制 | 效果层全开 |

**两个一起看最有价值**：editorial-verite 证明 skill 能干活，example-cyberpunk 证明 schema 能表达多复杂的设计。
