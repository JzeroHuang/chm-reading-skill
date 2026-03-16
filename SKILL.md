---
name: chm-reading
description: Use when the user provides a CHM help file and wants to read its content, search for information, or perform Q&A.
---

# CHM Reading Skill

## Overview
This skill provides a complete toolset for progressively reading and indexing Microsoft Compiled HTML Help (CHM) files. It allows the AI to extract relevant sections as Markdown, minimizing token usage while maintaining high context precision.

## Core Principle
**Index First, Read Later**: Avoid reading the entire CHM. Instead, build a JSON index and convert chapters to Markdown for targeted retrieval.

## When to Use
- When a user uploads or references a `.chm` file.
- When you need to answer technical questions based on a large CHM manual.
- When you need to provide a table of contents or search functionality for help documentation.

## Implementation Details

The skill is powered by a Node.js toolset located in `scripts/`.

### 1. Environment Setup
If Node.js or dependencies are missing, run the setup script:
```powershell
powershell -ExecutionPolicy Bypass -File scripts/setup.ps1
```

### 2. Standard Workflow

#### Step A: Build Index
Decompile the CHM and generate a JSON index + Markdown chapters.
```bash
node scripts/main.js build "path/to/file.chm"
```
*Note: This generates an `.chm_output/[filename]/` directory containing `index.json` and a `markdown/` folder.*

#### Step B: Explore Table of Contents
View available chapters to understand the document structure.
```bash
node scripts/main.js toc ".chm_output/[filename]/index.json"
```

#### Step C: Targeted Search
Find relevant sections based on keywords.
```bash
node scripts/main.js search ".chm_output/[filename]/index.json" "your query"
```

#### Step D: Read Content (Token Efficiency)
Retrieve the Markdown content of a specific section ID to answer questions.
```bash
node scripts/main.js read ".chm_output/[filename]/index.json" [section_id]
```

## Core Patterns

### Performance Optimization
The tool uses `worker_threads` for parallel processing. It can handle ~200 sections per second. Large files (10k+ sections) take about 1.5 minutes.

### Chinese Character Support
The tool automatically detects and decodes GBK/GB2312/UTF-8 encodings. If you see garbled text, ensure the source HTML files are correctly detected by `jschardet`.

## Advanced Strategy: Hybrid Intelligence Analysis

As an AI, you should not view CHM files in isolation. When encountering complex development or consulting tasks, you should adopt a multi-dimensional combination strategy, including but not limited to CHM documentation, online search, and source code analysis:

### 1. Decision Logic: When to Use CHM vs Other Sources
- **Prioritize CHM**: For querying specific version API parameters, library internal private interfaces, or details that cannot be found online due to network restrictions or outdated documentation.
- **Combine with Network/Community**: When CHM mentions a general library or error code but does not provide specific examples or community discussions.
- **Combine with Code/Reverse Engineering**: When CHM-described functionality does not match the source code you are currently modifying (reverse engineered or user-provided).

### 2. Cross-Source Verification Workflow
1.  **Clue Extraction**: Extract key class names or macro definitions from project source code.
2.  **Local Reference (CHM)**: Use the `search` command to locate the official definition and original design intent in the CHM.
3.  **Current State Analysis (Code)**: Combine with user's source code to determine if the actual logic follows the official documentation's recommendations.
4.  **Global Perspective (Web)**: If you find that the documentation describes a known bug or outdated feature, use `search_web` to find current community alternatives.

### 3. User Judgment Output
When providing final recommendations, label the intelligence sources, for example:
> “According to the **[CHM Documentation]**, this interface was deprecated in the 2026 edition; combined with **[Source Code Analysis]**, the current project still uses this interface, explaining why crashes occur; it is recommended to follow the latest migration plan found through **[Web Search]** for reconstruction.”

## 常见错误与防范
- **路径乱码**：如果解压路径包含空格或中文，务必使用引号包裹。
- **过度依赖旧文档**：CHM 可能是几年前的，务必确认其版本，并在必要时结合网络搜索验证实效性。
- **跳过索引**：除非文件极小，否则严禁直接读取整个解压目录，必须先 `build` 索引以节省 Token。

## 快速参考表

| 命令 | 用途 | 触发场景 |
|---------|---------|-------------|
| `build` | 反编译并建索引 | 首次遇到此 CHM 时 |
| `toc`   | 显示目录 | 探索文档结构/关键词定位 |
| `search`| 关键字搜索 | 寻找特定技术点 |
| `read`  | 获取 Markdown | 准备回答问题前读取正文 |

## 脚本位置
所有核心脚本存放于：`C:\Users\kingdee\.gemini\antigravity\skills\chm-reading\scripts\`
示例用法：
```bash
node C:\Users\kingdee\.gemini\antigravity\skills\chm-reading\scripts\main.js build "C:\docs\manual.chm"
```
