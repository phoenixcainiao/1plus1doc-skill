# dev-doc-pair（1+1 开发文档 Skill）

一个 Antigravity / Gemini Agent Skill：为一个功能主题整理或审阅成对的 Markdown 文档——《需求分析》+《解决思路 / 实现说明》。

## 安装

把 `dev-doc-pair` 文件夹放到以下任一位置：

- 全局（所有项目可用）
  - Windows：`%USERPROFILE%\.gemini\config\skills\dev-doc-pair\`
  - macOS / Linux：`~/.gemini/config/skills/dev-doc-pair/`
- 单个项目：`<项目根目录>/.agents/skills/dev-doc-pair/`

示例：

```bash
git clone <本仓库地址>
cp -r dev-doc-pair-skill/dev-doc-pair ~/.gemini/config/skills/
```

新开对话即可生效。

## 使用

在对话里提到“1+1 开发文档”“需求分析 + 实现说明”“审阅需求和技术文档”等即可触发。

## 目录结构

```
dev-doc-pair/
├── SKILL.md                         # 主流程
├── assets/requirements.md           # 需求分析模板
├── assets/implementation.md         # 详细设计与实现模板
└── references/diagram-and-review.md # 选图与验收检查
```
