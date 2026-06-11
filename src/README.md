# 文章预览卡片组件 — CSS 类名使用文档

## 结构层级

卡片组件由 4 个 CSS 类组成，层级关系如下：

```
.card                    ← 容器（根元素）
├── .card-image          ← 文章封面图
├── .card-title          ← 文章标题
└── .card-summary        ← 文章摘要
```

### HTML 结构示例

```html
<div class="card">
  <img class="card-image" src="cover.jpg" alt="文章配图">
  <h3 class="card-title">文章标题</h3>
  <p class="card-summary">文章摘要内容...</p>
</div>
```

---

## 类名说明

### `.card`

**角色**：最外层容器，包裹卡片所有子元素。

| 样式属性 | 值 | 说明 |
|---------|---|------|
| `max-width` | `var(--card-max-width)` | 卡片最大宽度 |
| `background-color` | `var(--card-bg)` | 卡片背景色 |
| `border-radius` | `var(--card-border-radius)` | 圆角大小 |
| `box-shadow` | `var(--card-shadow)` | 默认阴影 |
| `overflow` | `hidden` | 裁剪子元素溢出（确保图片圆角生效） |
| `transition` | `box-shadow` | 悬停时阴影过渡 |

> 悬停时阴影变为 `var(--card-shadow-hover)`。

---

### `.card-image`

**角色**：`.card` 的直接子元素，显示文章封面图片。

| 样式属性 | 值 | 说明 |
|---------|---|------|
| `width` | `100%` | 填满容器宽度 |
| `height` | `var(--card-image-height)` | 固定高度 |
| `object-fit` | `var(--card-image-object-fit)` | 图片裁剪方式 |
| `display` | `block` | 消除行内元素底部间隙 |

---

### `.card-title`

**角色**：`.card` 的直接子元素，显示文章标题文字。

| 样式属性 | 值 | 说明 |
|---------|---|------|
| `font-size` | `var(--card-title-font-size)` | 标题字号 |
| `font-weight` | `var(--card-title-font-weight)` | 标题字重 |
| `color` | `var(--card-title-color)` | 标题文字颜色 |
| `line-height` | `var(--card-title-line-height)` | 行高 |
| `margin` | `var(--card-padding) var(--card-padding) var(--card-title-margin-bottom)` | 上左右使用统一内边距，下方为独立间距 |

---

### `.card-summary`

**角色**：`.card` 的直接子元素，显示文章摘要，超出行数自动截断。

| 样式属性 | 值 | 说明 |
|---------|---|------|
| `font-size` | `var(--card-summary-font-size)` | 摘要字号 |
| `color` | `var(--card-summary-color)` | 摘要文字颜色 |
| `line-height` | `var(--card-summary-line-height)` | 行高 |
| `margin` | `0 var(--card-padding) var(--card-padding)` | 左右底部使用统一内边距 |
| `-webkit-line-clamp` | `var(--card-summary-max-lines)` | 最大显示行数（超出截断） |

---

## CSS 变量定义一览

所有变量在 `:root` 中定义，可在任意层级覆盖以实现自定义。

### 容器变量

| 变量名 | 默认值 | 说明 |
|--------|-------|------|
| `--card-bg` | `#ffffff` | 卡片背景色 |
| `--card-border-radius` | `8px` | 圆角半径 |
| `--card-shadow` | `0 2px 8px rgba(0,0,0,0.1)` | 默认阴影 |
| `--card-shadow-hover` | `0 4px 16px rgba(0,0,0,0.15)` | 悬停阴影 |
| `--card-max-width` | `360px` | 最大宽度 |
| `--card-transition-duration` | `0.3s` | 过渡动画时长 |
| `--card-padding` | `16px` | 文字区域内边距 |

### 图片变量

| 变量名 | 默认值 | 说明 |
|--------|-------|------|
| `--card-image-height` | `200px` | 图片固定高度 |
| `--card-image-object-fit` | `cover` | 图片填充模式 |

### 标题变量

| 变量名 | 默认值 | 说明 |
|--------|-------|------|
| `--card-title-font-size` | `1.25rem` | 标题字号 |
| `--card-title-color` | `#1a1a1a` | 标题颜色 |
| `--card-title-font-weight` | `600` | 标题字重 |
| `--card-title-line-height` | `1.4` | 标题行高 |
| `--card-title-margin-bottom` | `8px` | 标题与摘要的间距 |

### 摘要变量

| 变量名 | 默认值 | 说明 |
|--------|-------|------|
| `--card-summary-font-size` | `0.875rem` | 摘要字号 |
| `--card-summary-color` | `#666666` | 摘要颜色 |
| `--card-summary-line-height` | `1.6` | 摘要行高 |
| `--card-summary-max-lines` | `3` | 最大显示行数 |

---

## 自定义示例

通过在 `.card` 元素上覆盖变量即可创建不同风格的变体：

```html
<!-- 蓝色主题卡片 -->
<div class="card" style="
  --card-title-color: #0055aa;
  --card-border-radius: 16px;
  --card-shadow: 0 4px 12px rgba(0, 85, 170, 0.2);
">
  <img class="card-image" src="cover.jpg" alt="配图">
  <h3 class="card-title">自定义标题颜色</h3>
  <p class="card-summary">通过覆盖变量快速定制卡片风格。</p>
</div>
```

也可以在 CSS 中针对特定场景批量覆盖：

```css
.card.card--dark {
  --card-bg: #1e1e1e;
  --card-title-color: #f0f0f0;
  --card-summary-color: #aaaaaa;
  --card-shadow: 0 2px 8px rgba(0, 0, 0, 0.4);
}
```
