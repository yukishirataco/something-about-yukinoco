# AGENTS.md - 樱田雪野人物展示页面

## 项目概述

这是一个纯 HTML + CSS + JS 的静态网页项目，用于展示二次元人物"樱田雪野"的设定页面。不使用任何构建工具或框架。

## 目录结构

```
yukinoko-web/
├── PROMPT.md              # 需求文档
├── AGENTS.md              # 本文件 - 给 AI 代理的指南
├── yukino-profile.html    # 主页面（所有代码都在此文件中）
├── serafuku-cat.png       # 猫耳制服设定图
└── spring-fold.png        # 春装设定图
```

---

## 1. 构建/测试/运行命令

### 运行方式

由于是纯静态页面，直接用浏览器打开 `yukino-profile.html` 即可预览：

```bash
# Windows
start yukino-profile.html

# macOS
open yukino-profile.html

# Linux
xdg-open yukino-profile.html
```

或使用本地服务器：

```bash
# Python 3
python -m http.server 8000
# 访问 http://localhost:8000/yukino-profile.html

# Node.js (如果安装了 serve)
npx serve .
```

### 测试

本项目**没有自动化测试**。测试方式：
1. 手动在浏览器中打开页面
2. 检查各项功能：图片点击查看器、hashtag 跳转、响应式布局
3. 在不同屏幕尺寸下验证布局

### 代码检查

本项目**没有配置 lint 或 formatter**。如需规范化可手动使用：
- HTML: W3C Validator
- CSS: stylelint
- JS: eslint

---

## 2. 代码风格指南

### 2.1 整体结构

- **单文件模式**: 所有 CSS、HTML、JS 写在 `yukino-profile.html` 一个文件中
- **顺序**: `<style>` 在 `<head>` 内，`<script>` 在 `</body>` 前
- **缩进**: 4 空格

### 2.2 HTML 规范

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>页面标题</title>
</head>
<body>
    <!-- 内容 -->
    <script>
        // JS 代码
    </script>
</body>
</html>
```

- 使用语义化标签 (`<header>`, `<main>`, `<section>`, `<nav>`)
- 属性值使用双引号
- 自闭合标签不使用斜杠 (`<img>` 而非 `<img/>`)
- id 使用 kebab-case (`image-viewer`)
- class 使用 kebab-case (`sidebar`, `image-container`)

### 2.3 CSS 规范

```css
/* 注释格式 */
.selector {
    property: value;
    /* 嵌套注释 */
}

.class-name {
    /* 使用 4 空格缩进 */
    background-color: #DBC8B6;
    color: #000;
    font-size: 1rem;
}
```

- **选择器**: 类名优先，少用 id，避免元素选择器嵌套过深
- **属性顺序**: display → position → box-model → visual → typography → other
- **颜色**: 优先使用十六进制 (如 `#DBC8B6`, `#D32E5E`)
- **单位**: 字体间距用 `px`，响应用 `rem`，式考虑 `%` 和 `vw`
- **响应式**: 使用 `@media (max-width: 768px)` 断点

### 2.4 JavaScript 规范

```javascript
// 常量
const CONSTANT_VALUE = 'value';

// 函数
function functionName(param) {
    if (param) {
        return true;
    }
    return false;
}

// 事件监听
element.addEventListener('click', function(e) {
    // 处理逻辑
});

// DOM 获取
const element = document.getElementById('elementId');
const elements = document.querySelectorAll('.class');
```

- **变量**: 使用 `const` / `let`，不使用 `var`
- **函数**: 优先使用函数声明或箭头函数
- **DOM 操作**: 使用 `const` 缓存 DOM 引用，避免重复查询
- **事件**: 优先使用 `addEventListener`，考虑事件委托
- **命名**: 变量/函数用 camelCase，CSS 类用 kebab-case

### 2.5 命名约定

| 类型 | 命名方式 | 示例 |
|------|----------|------|
| CSS 类 | kebab-case | `.image-container`, `.social-icon` |
| CSS id | kebab-case | `#imageViewer`, `#closeButton` |
| JS 变量/函数 | camelCase | `closeViewer`, `scrollToImageByHash` |
| HTML 属性 | kebab-case | `data-title`, `class` |

### 2.6 错误处理

- JS 中使用 `try-catch` 包裹可能出错的代码
- 事件监听添加错误处理
- 不存在的 DOM 元素操作前检查

```javascript
const element = document.getElementById('id');
if (element) {
    element.addEventListener('click', handler);
}
```

### 2.7 颜色规范

项目使用以下品牌色：

| 用途 | 颜色名称 | Hex |
|------|----------|-----|
| 主背景 | 淡粉色 | `#DBC8B6` |
| 强调色 | PANTONE 莓红色 | `#D32E5E` |
| 文字 | 黑色 | `#000` |
| 背景白 | 半透明白 | `rgba(255, 255, 255, 0.9)` |

---

## 3. 开发工作流

1. **修改代码**: 直接编辑 `yukino-profile.html`
2. **预览**: 用浏览器打开文件或启动本地服务器
3. **验证**: 检查所有功能正常
4. **提交**: 如果需要版本控制，提交更改

---

## 4. 注意事项

- 本项目为静态页面，无需 Node.js 或任何包管理器
- 图片文件需与 HTML 文件在同一目录
- 修改 PROMPT.md 后可能需要更新 HTML 以匹配新需求
