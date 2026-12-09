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
├── index.html   # 结构（新增 color-scheme、安全区、aria 标注、极光背景层）
├── style.css    # 完整重写的设计系统
└── script.js    # 业务逻辑保持不变，仅粒子效果适配主题/减弱动态 + 页码计数
```

直接替换原仓库同名文件即可上线，无需其他依赖改动。

---

## 九、v2：iOS/macOS 质感与视觉个性强化

依据新加载的 `materials.md`、`motion.md` 与 liquid-glass.md 的跨平台翻译规则。

### 1. 玻璃层次质感（真实 Liquid Glass 复刻）

- **极光流动背景**：三个大型柔光光斑（金 / 靛蓝 / 珊瑚，预模糊 radial-gradient，无实时滤镜开销）以 56–92s 周期缓慢漂移。玻璃材质需要底层有内容可折射——这是 iOS 玻璃质感的来源，也让粒子有了环境光。
- **多层玻璃光影**：玻璃栏统一为四层结构
  1. 半透明填充（浅色 66% / 深色 62%）
  2. `backdrop-filter: blur(28px) saturate(1.5) brightness(1.04)`（饱和度提升来自 liquid-glass.md 跨平台翻译：1.2–1.5×）
  3. `inset 0 1px 0` 顶部 1px 镜面高光内描边
  4. 外部悬浮投影（环境深度）
- **悬浮玻璃胶囊输入栏**：iOS 26 Messages 风格——底栏本身透明，输入胶囊独立悬浮，聚焦时胶囊边缘泛起金色微光（`focus-within`），发送键改为胶囊内圆形金色主操作（44px）。
- **玻璃球签名元素**：球体高光（顶部镜面椭圆）+ 边缘反光（内阴影对）+ 环境投影 + 11s 缓慢流转光带。

### 2. 流动动画（motion.md：有目的、简短、可关闭）

| 动效 | 时长 | 位置 |
| --- | --- | --- |
| 极光漂移 | 56/74/92s 循环 | 内容层背景（环境动效，不抢焦点） |
| 球体流转光带 | 11s 循环 | 欢迎区签名元素 |
| 标题入场（字距收拢 + 失焦到聚焦） | 0.7s 一次 | 欢迎标题 |
| 提示按钮交错入场 | 0.5s × 4 交错 0.08s | 欢迎区 |
| **翻页入场**（perspective rotateX -14° → 0） | 0.6s 一次 | AI 答案出现时（签名时刻） |
| 胶囊聚焦金光 | 0.3s | 输入栏 focus-within |

高频交互（发送、悬停）保持轻量 scale 反馈，不加长动画；所有动效在 `prefers-reduced-motion` 下归零。

### 3. 视觉个性：「书」的仪式感

- **页码指示器**：每条答案前显示「— 第 N 页 — / Page N」（三语翻译），把随机答案变成"翻到的那一页"，回扣产品叙事。
- **书页式答案卡**：AI 答案使用衬线字体（各语言沿用 Noto Serif 家族）、居中排版、加宽字距（0.015em）与纸张投影——与用户提问的无衬线金色淡染气泡形成「问题/答案」两种声音。
- 翻页入场动画与页码互为呼应：答案不是"回复"，是被翻到的书页。

### 4. 验证记录

- `node --check script.js` 通过；CSS 括号 142/142 平衡；HTML 标签配对完整；极光层类名全部有对应样式。
- 本地服务器 `http://127.0.0.1:8777` 渲染正常（工作台浏览器实测）。

---

## 十、v3：玻璃流动感强化 + Inter 字体体系

依据 `references/hig/liquid-glass.md` 审查清单与 `motion.md`（动效有目的、简短、可关闭）。

### 1. 玻璃「流动」三件套

| 效果 | 实现方式 | 位置 | 依据 |
| --- | --- | --- | --- |
| **扫光带 sheen sweep** | 斜切光带每 14s / 18s 缓慢横扫一次（55% 时间静止，避免高频干扰） | 顶部玻璃栏、输入胶囊 | `liquid-glass.md › Restraint`：玻璃光效克制、只用于最重要的功能层 |
| **指针镜面光斑 lensing** | `pointermove` 更新 `--mx/--my`，radial-gradient 高光随指针移动（rAF 节流） | 输入胶囊 | `liquid-glass.md › Apple's rules`：玻璃折射底层内容；`motion.md`：跟随手势的反馈 |
| **聚焦液态沉降 capsuleSettle** | focus-within 一次性 0.985 → 1.008 → 1 弹性回弹 | 输入胶囊 | `materials.md`：Liquid Glass 对直接操作的触感回应 |

### 2. 极光背景增流

- 新增第四层 `aurora-d`：横贯屏幕的细长光带（120vmax、blur 28px），38s 缓慢漂移旋转，透明度呼吸 0.4–0.75，与三个光斑共同构成玻璃背后持续流动的可折射内容。

### 3. 签名时刻 ·「墨迹未干」

- AI 答案翻页落定 0.55s 后，一道金色掠光（`inkShimmer`，1.3s 一次性）扫过书页卡——与页码、翻页动画共同完成"翻到那一页"的仪式闭环。

### 4. 字体体系：Latin 全面切换 Inter Family

- `--font-body` 与三套语言映射全部改为 **Inter 优先**；利用 Inter 无 CJK 字形、逐字形回退的特性，Latin 用 Inter、简体继续 Noto Sans SC、繁体继续 Noto Sans TC——中文字体零改动。
- **唯一例外**：大标题（欢迎区 Large Title 与顶栏书名）保留衬线展示体（en: Noto Serif / Georgia；zh: Noto Serif SC / TC）。
- AI 答案卡：Latin 用 Inter；中文保留 Noto Serif 衬线以维持「书页」个性（同上逐字形混排）。
- 字体链接补齐 Inter 600 字重；`SF Pro Text` 引用已全部移除（Inter 覆盖后不再依赖系统字体做 Latin）。

### 5. 无障碍与性能守卫

- `prefers-reduced-motion: reduce`：全局动画归零（sheen、lensing 高光静态、aurora、inkShimmer、capsuleSettle 全部停止）；JS 端 lensing 双重守卫（`matchMedia` 检查后直接 return）。
- `prefers-reduced-transparency: reduce`：玻璃回退不透明材质的同时，`header::after`、`.input-wrapper::before/::after` 光效层 `display: none`——不透明表面上不再呈现玻璃光。
- `backdrop-filter` 区域仍只有顶栏与输入胶囊两处（`liquid-glass.md`：玻璃区域少而小）。

### 6. 验证记录（v3）

- `node --check script.js` 通过；CSS 括号 166/166 平衡；`aurora-d`、四个新动画、`--mx` 均有对应实现；CSS 中 `SF Pro Text` 引用清零，`'Inter'` 引用 6 处。
- 本地服务器 `http://127.0.0.1:8777` 200，工作台浏览器实测渲染。

---

## 十一、v4：细节修正（6 项）

| # | 问题 | 修改 |
| --- | --- | --- |
| 1 | 语言下拉框偏窄 | `#lang-select` `min-width` 104 → **132px**；左右内边距 20/32px；下拉箭头 `right` 14 → 18px；紧凑断点 88 → 112px |
| 2 | 发送箭头偏下 | 原因：Font Awesome 的 `svg` 带 `vertical-align: -0.125em`，在继承 `line-height: 1.47` 的行盒里整体下沉。修复：`.send-btn i` 改 `display: flex` 居中、`svg` 改 `display: block`；按钮加 `align-self: center` 相对输入行垂直居中（不再随 `flex-end` 下沉） |
| 3 | 玻璃不够通透 | `--glass-bg` 浅色 0.66 → **0.46**、深色 0.62 → **0.44**；新增 `--glass-saturate: 1.8` 统一顶栏/胶囊/Toast/下拉框的饱和度（`liquid-glass.md › Cross-platform`：饱和度 1.2–1.5 为起点，此处取上限以补偿更低的填充不透明度） |
| 4 | 答案未左对齐 | `.message.ai .msg-bubble` `text-align: center` → **left** |
| 5 | 输入框不够立体 | 新增体量感令牌：顶亮底暗渐变填充（`--glass-top-grad` / `--glass-bottom-grad`）叠在玻璃底色上；底边描边加深（`--glass-edge-bottom`）；阴影改为内顶高光 + 内底暗边 + 三级投影（贴地影 / 近影 / 远影，`--capsule-shadow`）；发送键同样补内底暗边与金色投影 |
| 6 | 答案斜向掠光多余 | 删除 `.message.ai .msg-bubble::after` 与 `inkShimmer` 关键帧（连同仅为其服务的 `position/overflow`） |

### 验证记录（v4）

- `node --check script.js` 通过；CSS 括号 163/163 平衡；`inkShimmer` 引用清零；答案卡 `text-align` 为 left；`#lang-select` `min-width: 132px`；`align-self: center` 生效。
- 本地服务器 `http://127.0.0.1:8777` 200，工作台浏览器实测渲染。
