# Anthropic 知识图谱

一个关于 Anthropic 的中文知识图谱网站，包含研究论文、官方博客、访谈、公开文档等内容的知识网络。

## 特点

- **研究论文**：Constitutional AI、RLHF、Sleeper Agents 等核心论文
- **官方博客**：AI安全观点、产品发布、研究进展
- **访谈**：Dario Amodei 等高管的深度访谈
- **公开文档**：使命声明、负责任扩展策略、模型卡
- **核心概念**：15+ 个 AI 安全与研究概念卡片
- **研究方法**：可操作的 AI 安全研究方法论
- **关键人物**：Anthropic 核心团队与行业影响者

## 技术栈

- Python 静态站点生成器
- Obsidian vault 作为内容源
- GitHub Pages 部署
- Notion 暖米色 + 海军蓝侧栏设计系统

## 本地构建

```bash
pip install pyyaml markdown
python3 build_anthropic.py
```

生成的静态站点在 `site/` 目录。

## 部署

推送到 `main` 分支会自动触发 GitHub Actions 部署到 GitHub Pages。

## 作者

- **滔哥** & **Claude Code**

## 致谢

知识图谱构建流程参考 [lhx-knowledge-graph](https://github.com/hongxing/lhx-knowledge-graph) skill。
