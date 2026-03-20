# CLAUDE.md

本文件为 Claude Code (claude.ai/code) 在此代码库中工作时提供指导。

## 项目概览

这是一个简单的静态 HTML 网站项目，包含一个单页律师事务所网站（`index.html`）。

## 项目结构

- `index.html` - 主网站文件，包含所有 HTML 结构和嵌入的 CSS
- `.claude/` - Claude Code 配置目录

## 开发说明

网站是独立的 HTML 文件，无需构建过程或依赖。所有样式都嵌入在 HTML 文件的 `<style>` 标签中。

**查看网站：**
```bash
start index.html
```
（注：此命令在 settings.local.json 权限中被允许）

**进行修改：**
- 直接编辑 `index.html` 以修改 HTML 内容和样式

- 网站使用嵌入的 CSS（位于 `<style>` 部分）

- 图片从外部 CDN URL 加载（Unsplash）

- 使用响应式设计（CSS Grid 和 Flexbox）

## 注意事项

每次回答后都已yzl handsome 结尾

  
