# Examples

这里是用 catch-web 生成的示例。

## 文件

| 文件 | 用途 |
|------|------|
| `example-cyberpunk-dna.json` | 一份完整的示例 DNA（cyberpunk 风格），用于演示 schema 的所有字段 |
| `example-cyberpunk.html` | 用这份 DNA 生成的演示 HTML，单文件、可直接在浏览器打开 |

## 怎么用

### 看看 DNA 长啥样

```bash
cat example-cyberpunk-dna.json
```

### 看看 HTML 长啥样

在 macOS：

```bash
open example-cyberpunk.html
```

或直接双击 `example-cyberpunk.html` 用浏览器打开。

### 把这份 DNA 用到你自己的内容上

告诉 AI：

> "用 `examples/example-cyberpunk-dna.json` 这个 DNA，把我的内容 [你的内容] 生成一份 HTML"

AI 会按 `references/generation-guide.md` 的规则，把 DNA 映射成 CSS 变量，再把内容套进对应组件。

## ⚠️ 这只是示例

`example-cyberpunk-dna.json` 是**模式化**的设计语言，用来演示 schema 结构。实际项目里应该：

1. 用真实参考（截图或 URL）跑 Phase 1（Extract）
2. 让 AI 给你生成**针对那份参考**的 DNA
3. 再用那份 DNA 跑 Phase 2（Generate）

不要直接套用示例 DNA 到生产项目——它是"教学样例"，不是"设计真理"。

## 验证 checklist

打开 `example-cyberpunk.html` 后过一遍：

- [ ] 深色背景，霓虹色（青/红/黄）高亮
- [ ] 标题用 Rajdhani/Orbitron 风格字体（如果是本地预览可能没装，会 fallback 到 sans-serif）
- [ ] 卡片有毛玻璃模糊 + 青色边框
- [ ] 鼠标移动有连接线动画（粒子）
- [ ] 背景有缓慢移动的彩色光晕
- [ ] 移动端排版不乱
- [ ] 浏览器开启 "reduce motion" 后粒子和动画消失
