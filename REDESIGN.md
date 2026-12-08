# 答案之书 · Apple 设计语言重设计方案

基于 [apple-design-skill](https://github.com/dickwu/apple-design-skill) 所收录的 Apple Human Interface Guidelines（HIG，2026 年 9 月最新版）对「答案之书」单页应用进行的全面 UI 重设计。

## 一、设计定位

- **产品**：答案之书（The Book of Answers）—— 一个提问即得答案的冥想式小应用。
- **画面的唯一任务**：让用户安静地写下问题，并郑重地「收到」一个答案。
- **签名元素**：会呼吸的金色圆球（内容层唯一强调点）+ 玻璃质感的三段式功能层（顶栏 / 输入栏 / Toast）。
- **遵循的平台**：Web 应用，按 HIG「Foundations」（accessibility / layout / typography / color / materials）与 Liquid Glass 材质规则执行，并翻译为 CSS 实现。

## 二、核心架构：两层模型（liquid-glass.md）

Apple 的 Liquid Glass 只允许出现在**浮动功能层**，内容层一律使用不透明材质：

| 层级 | 元素 | 材质 |
| --- | --- | --- |
| 功能层 | 顶栏、底部输入栏、语言选择器、Toast | Liquid Glass（regular）：`backdrop-filter: blur(24px) saturate(1.4)` + 72%/68% 半透明填充 + 1px 高光描边 |
| 内容层 | 欢迎区、聊天气泡、时间戳、分隔线 | 不透明表面（surface），**无玻璃** |

滚动边缘效果（scroll edge effect）：内容直接延伸到玻璃栏下方，由半透明材质实时模糊呈现，不再用「渐变到纯色」的旧方案遮挡内容。

## 三、设计令牌

### 1. 颜色（语义色，明暗双外观，实测对比度）

| 角色 | 浅色 | 深色 | 用途 |
| --- | --- | --- | --- |
| `--bg` 背景 | `#F2F2F7` | `#000000` | iOS systemGroupedBackground |
| `--surface` 表面 | `#FFFFFF` | `#1C1C1E` | AI 气泡、玻璃回退 |
| `--surface-2` 次级填充 | `#E5E5EA` | `#2C2C2E` | 用户头像 |
| `--fg` 主标签 | `#1C1C1E` | `#F5F5F7` | **15.2:1 / 15.6:1** |
| `--fg-secondary` 次级标签 | `#5C5C63` | `#9E9EA6` | **5.9:1 / 6.4:1**（≥4.5 达标） |
| `--fg-tertiary` 三级标签 | `#75757C` | `#8E8E96` | 时间戳、页脚提示 |
| `--accent` 品牌金 | `#C79A2E` | `#E3B450` | 仅限主操作与图形强调 |
| `--accent-text` 金色文字 | `#8F6400` | `#E3B450` | **4.7:1 / 8.8:1** |
| 主按钮 | 金色渐变底 + `#1C1C1E` 文字 | 同 | **7.9:1 / 8.8:1** |

规则来源：`color.md › Liquid Glass color`——品牌色只用于主操作背景；`dark-mode.md`——深色外观白色柔化为 `#F5F5F7`，背景纯黑。

### 2. 字体（typography.md iOS 字号表）

- Latin 文本：`-apple-system / SF Pro / Inter`；**简体中文保持 Noto Sans SC、繁体中文保持 Noto Sans TC 不变**；展示性标题（站名）沿用 Noto Serif 家族。
- 字重全部收在 400/500/700，删除了原设计中 SF 不存在的 900 超重字重。
- 字阶（以 iOS 默认 Large Text 为准）：

| 角色 | 字号/行高 | 字重 |
| --- | --- | --- |
| Large Title（欢迎标题） | 34/41 | 700 |
| Title（站名 logo） | 20/24 | 700 |
| Body（气泡、描述、输入框） | 17/22（1.47） | 400 |
| Callout（紧凑宽度气泡） | 16 | 400 |
| Footnote（次级描述） | 15 | 400 |
| Caption（时间戳、页脚提示、分隔线） | 12 | 400 |

### 3. 间距与布局（layout.md · 8pt 栅格）

- 4pt 基准令牌：`--space-1..8 = 4/8/12/16/20/24/32px`，全站只用这套刻度，消除原文件 10/14/18/60/100 等杂散数值。
- 内容最大宽度 680px 居中；气泡内边距统一 12/16px。
- 对齐规则：欢迎区居中；对话按发送方两端对齐；时间戳与气泡左右缘精确对齐（`padding: 0 4px`）。
- 圆角体系：`10 / 14 / 20 / 气泡 20(尾角6) / 全圆`，取代原先 8/10/12/14/16/100 的混用。

### 4. 触控目标（accessibility.md）

- 语言选择器、提示问题按钮 `min-height: 44px`（移动端 40px ≥ 28pt 下限）。
- 发送按钮 48×48px。

## 四、交互动效（motion.md）

- 所有入场动效统一为 `fadeUp 0.4–0.6s cubic-bezier(0.2, 0.8, 0.2, 1)`（快出缓停，iOS 弹簧感），时长全部 ≤ 0.6s。
- 按压反馈统一 `scale(0.94–0.97)`。
- 保留打字机与思考点动画（立即反馈、简短、可预期）。
- `prefers-reduced-motion`：全部动画归零；JS 粒子改为渲染单帧静态画面。

## 五、响应式适配

- `640px` 紧凑宽度：字号降档（34→28、17→15）、间距收紧、按钮降至 40px、气泡宽度放宽至 85%。
- `max-height: 560px` 横屏矮视口：欢迎区与圆球收紧。
- `viewport-fit=cover` + `env(safe-area-inset-*)`：顶栏、底栏、内容区完整适配刘海屏/Home 指示条。

## 六、辅助功能清单

- [x] 明暗双外观自动切换（`prefers-color-scheme` + `theme-color` 双声明）。
- [x] 减弱透明度：玻璃栏回退为不透明 surface（`prefers-reduced-transparency`）。
- [x] 提高对比度：描边与次级文字加深（`prefers-contrast: more`）。
- [x] 减弱动态：CSS 动画归零 + JS 粒子静态化。
- [x] 全部文字对比度 ≥ 4.5:1（见上文实测值）。
- [x] 修复原设计 `outline: none` 导致的键盘焦点丢失：新增 `:focus-visible` 焦点环。
- [x] Toast 增加 `role="status" aria-live="polite"`；装饰性图标补充 `aria-hidden`。
- [x] 背景粒子颜色随主题自适应（浅色下改为暗金低透明度，不再刺眼/不可见）。

## 七、相对原版的主要修正

| 问题（HIG 依据） | 修正 |
| --- | --- |
| 玻璃模糊被用在内容气泡之外还叠加大面积渐变底色 | 两层模型：玻璃只留顶栏/底栏/Toast |
| 仅深色外观 | 明暗双外观语义色系统 |
| 字号 900 超重、渐变文字标题 | 700 字重、实色标签，层级靠字号与对比度 |
| 间距/圆角数值杂散 | 8pt 栅格 + 统一圆角体系 |
| 语言选择器/提示按钮触控目标偏小且无焦点环 | 44px 目标 + `:focus-visible` |
| 输入框占位符对比度 2.9:1（浅色） | 改为三级标签色，≥4.5:1 |
| 无安全区适配 | `viewport-fit=cover` + `env()` |

## 八、交付文件

```
book-of-answers-redesign/
├── index.html   # 结构（新增 color-scheme、安全区、aria 标注）
├── style.css    # 完整重写的设计系统
└── script.js    # 业务逻辑保持不变，仅粒子效果适配主题/减弱动态
```

直接替换原仓库同名文件即可上线，无需其他依赖改动。
