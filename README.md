# Inkwell Blue Pro & Dark

一套基于 [Inkwell Blue](https://github.com/WisperZ/typora-theme-inkwell-blue)（原上游为 [toxic-19/typora-theme-inkwell](https://github.com/toxic-19/typora-theme-inkwell)）二次开发的 **Typora 双色护眼主题**，包含 **护眼亮色版（Inkwell Blue Pro）** 与 **柔和暗黑版（Inkwell Blue Dark）**，面向长时间技术阅读、代码笔记与文档排版场景。

## 主题一览

| 主题名称 | CSS 文件 | 风格定位 | 正文背景 | 代码块背景 | 注释色值 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Inkwell Blue Pro** | `inkwell-blue-pro.css` | 通透柔和护眼纸白 | `#f8f8f6` | `#f3f4f5` | `#54636f` |
| **Inkwell Blue Dark** | `inkwell-blue-dark.css` | 柔和深墨蓝暗黑 | `#1c222b` | `#151a22` | `#869db3` |

## 主要改进

- **护眼亮暗双主题**：
  - `Inkwell Blue Pro` 将纯白背景调整为通透低眩光自然纸白（`#f8f8f6`），去除了冷蓝灰雾感，同时保留 Inkwell Blue 清爽的蓝色点缀；打印与导出 PDF 时自动恢复纯白纸底。
  - `Inkwell Blue Dark` 采用柔和深墨蓝底色（`#1c222b`），完整适配正文、侧边栏、大纲、标题栏、右键菜单、快捷键搜索、弹窗、源码模式、表格、引用块、数学公式及 Mermaid 暗色图表。
- **修复代码块视觉干扰**：
  - 精确限定 `<pre>` 样式作用域，消除 CodeMirror 每行 `<pre class="CodeMirror-line">` 出现多余边框与阴影造成的横线「眼晕」问题，代码块恢复平滑整洁的单一画布。
- **优化中文代码注释清晰度**：
  - 代码块 `--font-mono` 补全中文字体回退（英文/数字使用自带 `JetBrains Mono`，中文优雅回退至 `Noto Sans SC` / `Microsoft YaHei UI` / `PingFang SC`，避免 Windows 下退化为细笔画宋体）。
  - 代码注释取消斜体（`font-style: normal`），消除中文合成斜体锯齿发虚，并将亮/暗色注释对比度提升至 WCAG AA+ 级别。
- **独立目录，零冲突共存**：
  - 使用独立字体目录 `inkwell-blue-pro/`，与原版 `inkwell-blue.css` 及 `inkwell-blue/` 完全隔离，可同时安装并随时在菜单内切换对比。

## 兼容性

- 适用于 **Typora 1.x**（Windows / macOS / Linux）。

## 目录结构

```text
.
├── inkwell-blue-pro.css                 # 护眼亮色版主题
├── inkwell-blue-dark.css                # 柔和暗黑版主题
├── inkwell-blue-pro/
│   ├── JetBrainsMono-Regular.woff2      # 随主题打包的 JetBrains Mono 字体（SIL OFL 1.1）
│   └── OFL-JetBrainsMono.txt            # 字体许可文件
├── demo/
│   └── theme-preview.md                 # 全元素样式预览文档
├── screenshots/                         # 预览截图目录
├── LICENSE                              # MIT License（适用于主题样式与文档）
├── OFL-JetBrainsMono.txt                # JetBrains Mono 字体许可（SIL OFL 1.1）
└── THIRD_PARTY_NOTICES.md               # 第三方开源组件与上游署名说明
```

## 安装方法

1. 打开 Typora，进入 **`文件 → 偏好设置 → 外观 → 打开主题文件夹`**。
2. 将以下 **3 项** 一并复制到 Typora 主题文件夹根目录（**请务必保留 `inkwell-blue-pro/` 字体文件夹**）：
   - `inkwell-blue-pro.css`
   - `inkwell-blue-dark.css`
   - `inkwell-blue-pro/`
3. **完全关闭并重启 Typora**。
4. 在顶部菜单 **`主题`** 中选择 **Inkwell Blue Pro** 或 **Inkwell Blue Dark** 即可使用。
5. 可直接用 Typora 打开 [`demo/theme-preview.md`](./demo/theme-preview.md) 预览各 Markdown 元素的实际渲染效果。

## 致谢与开源许可

本项目为二次开发衍生作品，完整保留各上游项目的开源协议与版权声明：

- **原版主题**：[Inkwell](https://github.com/toxic-19/typora-theme-inkwell) by `toxic-19`（MIT License）
- **直接上游**：[Inkwell Blue](https://github.com/WisperZ/typora-theme-inkwell-blue) by `WisperZ`（MIT License）
- **随主题打包字体**：[JetBrains Mono](https://github.com/JetBrains/JetBrainsMono)（SIL Open Font License 1.1，详见 [`OFL-JetBrainsMono.txt`](./OFL-JetBrainsMono.txt)）

> **许可边界说明**：本仓库的 CSS 主题样式与文档采用 [MIT License](./LICENSE)；随主题打包的字体文件 `inkwell-blue-pro/JetBrainsMono-Regular.woff2` 独立遵循 [SIL OFL 1.1](./OFL-JetBrainsMono.txt)，未更改其开源协议。本仓库仅在 CSS 中引用系统字体名称，不包含任何商业系统字库文件。完整声明请见 [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)。
