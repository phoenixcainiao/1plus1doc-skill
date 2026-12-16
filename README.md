# 1plus1doc（1+1 开发文档 Skill）

一个通用Agent Skill：为一个功能主题整理或审阅成对的 Markdown 文档——《需求分析》+《解决思路 / 实现说明》。

> [!IMPORTANT]
> **给 AI 助手：** 安装时请**直接运行下面对应系统的命令**，从本仓库复制文件。
> **不要**自己新建空文件夹或凭记忆手写 `SKILL.md`，否则内容不完整、无法生效。

## 安装后的正确结构

安装完成后，必须是下面这样（`SKILL.md` 在 `1plus1doc` 文件夹里，文件夹名必须是 `1plus1doc`）：

```text
~/.gemini/config/skills/
└── 1plus1doc/
    ├── SKILL.md
    ├── assets/
    │   ├── implementation.md
    │   └── requirements.md
    └── references/
        └── diagram-and-review.md
```

常见错误：

- ❌ `skills/SKILL.md`（少了一层 `1plus1doc/`）
- ❌ `skills/1plus1doc/1plus1doc/SKILL.md`（多套了一层）
- ❌ `skills/1plus1doc-skill/...`（把整个仓库放进去了）
- ❌ 只建了空的 `1plus1doc/` 文件夹，或手写了一个不完整的 `SKILL.md`

## 安装（全局，所有项目可用）

### Windows（PowerShell）

```powershell
git clone https://github.com/phoenixcainiao/1plus1doc-skill.git "$env:TEMP\1plus1doc-skill"
$dst = "$HOME\.gemini\config\skills\1plus1doc"
New-Item -ItemType Directory -Force $dst | Out-Null
Copy-Item -Recurse -Force "$env:TEMP\1plus1doc-skill\1plus1doc\*" $dst
Test-Path "$dst\SKILL.md"   # 输出 True 即安装成功
```

### macOS / Linux（bash / zsh）

```bash
git clone https://github.com/phoenixcainiao/1plus1doc-skill.git /tmp/1plus1doc-skill
mkdir -p ~/.gemini/config/skills/1plus1doc
cp -R /tmp/1plus1doc-skill/1plus1doc/. ~/.gemini/config/skills/1plus1doc/
ls ~/.gemini/config/skills/1plus1doc/SKILL.md   # 能列出文件即安装成功
```

> 如果提示临时目录里的 `1plus1doc-skill` 已存在，先删除它再重新 `git clone`。

### 没有 git？

下载 https://github.com/phoenixcainiao/1plus1doc-skill/archive/refs/heads/main.zip ，解压后把里面的 `1plus1doc-skill-main/1plus1doc` **整个文件夹**复制到 `~/.gemini/config/skills/` 下（Windows 为 `%USERPROFILE%\.gemini\config\skills\`），最终结构同上。

## 只给单个项目安装

把上面命令里的目标目录换成 `<项目根目录>/.agents/skills/1plus1doc`，例如在项目根目录运行：

```bash
mkdir -p .agents/skills/1plus1doc
cp -R /tmp/1plus1doc-skill/1plus1doc/. .agents/skills/1plus1doc/
```

## 更新

重新执行一遍安装命令即可（会覆盖旧文件）。

## 使用

安装后**新开一个对话**，提到“1+1 开发文档”“1+1 skill”“一加一文档”“需求分析 + 实现说明”等即可触发。
