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

## 进阶策略：混合情报分析 (Hybrid Intelligence)

作为 AI，你不应孤立地看待 CHM 文件。当遇到复杂的开发或咨询任务时，应采取多维结合策略，包括但不限于 CHM 文档、在线搜索、源码分析等：

### 1. 决策逻辑：何时使用 CHM vs 其他来源
- **优先使用 CHM**：查询特定版本的 API 参数、库内部私有接口、由于网络墙或老旧文档在网上搜不到的细节。
- **结合使用网络、社区等**：当 CHM 提到某个通用库或错误代码，但未提供具体示例或社区讨论时。
- **结合使用代码、反编译等**：当 CHM 描述的功能与你当前正在修改的源码（反编译或用户提供）不符时。

### 2. 跨源验证工作流
1.  **线索提取**：从项目源码中提取关键类名或宏定义。
2.  **本地查阅 (CHM)**：使用 `search` 命令在 CHM 中定位其官方定义和原始设计意图。
3.  **现状分析 (代码)**：结合用户的源码，判断实际逻辑是否遵循了官方文档的建议。
4.  **全球视野 (Web)**：如果发现文档描述的是已知 Bug 或旧特性，使用 `search_web` 查找当前的社区替代方案。

### 3. 给用户的判断输出
在给出最终建议时，标注情报来源，例如：
> “根据 **[CHM 文档]** 的定义，该接口在 2026 版已被弃用；结合 **[源码分析]**，当前项目仍在使用该接口，这解释了为何会出现崩溃；建议按照 **[网络搜索]** 到的最新迁移方案进行重构。”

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
