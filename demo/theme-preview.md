---
title: Inkwell Blue Pro & Dark 样式预览
date: 2026-12-29
tags:
  - Typora
  - Theme
  - Markdown
---

# Inkwell Blue Pro & Dark 主题预览

本测试文档用于检验 **Inkwell Blue Pro（亮色护眼版）** 与 **Inkwell Blue Dark（柔和暗黑版）** 在长文本阅读、代码中文注释、表格、引用与图表场景下的整体观感。

## 1. 排版与行内元素

这是一段中英文混排正文，包含 **加粗强调**、*斜体文字*、==高亮标记==、~~删除线~~、快捷键 <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd>、行内代码 `Duration.ofSeconds(5)` 以及 [超链接示例](https://github.com/)[^1]。

> 引用块用于承载重要说明或设计原则。
>
> > 嵌套引用保持清晰的层级与柔和的边框过渡，在亮色和暗色模式下均不刺眼。

### 列表与任务清单

- 无序列表项一：检验中英文字距与行高舒适度
  - 嵌套子项：检验缩进与列表标记颜色
- 无序列表项二：验证护眼背景与文本对比度

1. 打开 Typora 主题目录
2. 复制 CSS 文件与 `inkwell-blue-pro/` 字体文件夹
3. 重启 Typora 并切换主题

- [x] 修复 CodeMirror 行级边框造成的「眼晕」问题
- [x] 修复代码中文注释字体回退与斜体发虚问题
- [x] 新增配套暗黑主题 `Inkwell Blue Dark`

---

## 2. 代码块与中文注释可读性测试

```java
import java.time.Duration;
import java.util.List;

public class DocumentIndexService {

    /** 索引分片名称（仅允许小写字母、数字与连字符） */
    private String indexName = "notes-default";

    /** 单次批量写入的最大文档数（默认 100 条） */
    private int batchSize = 100;

    /** 请求超时时间（默认 5 秒） */
    private Duration requestTimeout = Duration.ofSeconds(5);

    /**
     * 判断文档标题是否符合归档规范，并过滤空白条目。
     */
    public long countValidTitles(List<String> titles) {
        // 中文注释在正体与高对比度下保持清晰，不发虚、不刺眼
        return titles.stream()
                .filter(title -> title != null && !title.isBlank())
                .count();
    }
}
```

```cpp
#include <iostream>
#include <string>

// 验证 C++ 预处理指令、头文件与中文注释高亮效果
int main() {
    const std::string greeting = "Hello, Inkwell Blue Pro!";
    std::cout << greeting << std::endl;
    return 0;
}
```

## 3. 表格样式测试

| 主题名称 | 模式 | 正文背景 | 代码块背景 | 注释色值 |
| :--- | :--- | :--- | :--- | :--- |
| Inkwell Blue Pro | 护眼亮色 | `#f8f8f6` | `#f3f4f5` | `#54636f` |
| Inkwell Blue Dark | 柔和暗黑 | `#1c222b` | `#151a22` | `#869db3` |
| 原版 Inkwell Blue | 纯白亮色 | `#ffffff` | `#f7fafc` | `#7f8c98` |

## 4. 数学公式与 Mermaid 图表

$$
\text{Contrast Ratio} = \frac{L_1 + 0.05}{L_2 + 0.05} \ge 4.5
$$

```mermaid
flowchart LR
    A[Inkwell 原版 MIT] --> B[Inkwell Blue MIT]
    B --> C[Inkwell Blue Pro 亮色护眼]
    B --> D[Inkwell Blue Dark 柔和暗黑]
```

[^1]: 这是一条脚注示例，用于检查文末脚注区域在亮色与暗色模式下的清晰度。
