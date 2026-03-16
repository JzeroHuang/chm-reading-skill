# CHM Reading Skill

An AI skill for reading and indexing Microsoft Compiled HTML Help (CHM) files.

## Description
This skill provides a complete toolset for progressively reading and indexing CHM files. It allows the AI to extract relevant sections as Markdown, minimizing token usage while maintaining high context precision.

## Features
- Build searchable index from CHM files
- View table of contents
- Search for specific content
- Read sections in Markdown format
- Optimized for token efficiency
- Chinese character support
- Hybrid intelligence workflow integration

## Usage
1. Place the skill in your skills directory
2. When you have a CHM file, the skill will guide you through:
   - Building an index (`build` command)
   - Exploring the table of contents (`toc` command)
   - Searching for content (`search` command)
   - Reading specific sections (`read` command)

## Scripts
All core scripts are located in the `scripts/` directory:
- `main.js` - Entry point for all operations
- `chm_extractor.js` - Handles CHM decompilation
- `index_builder.js` - Creates searchable index
- `reader.js` - Reads content from index
- `setup.ps1` - PowerShell setup script

## Requirements
- Node.js
- 7z (for CHM extraction, installed via setup script)

## License
MIT