# my-skills

个人 Agent Skills 集合。一个 skill 占一个顶层子目录，可以直接装进 Claude Code、Cursor、Codex 等支持 `SKILL.md` 的工具。

## Skills

| Skill | 用途 |
| --- | --- |
| [experience-triage](experience-triage/SKILL.md) | 任务做完后，判断学到的经验该写进 hook、脚本、CLAUDE.md 还是新 skill |

## 目录约定

```text
my-skills/
├── CLAUDE.md                 仓库地图
├── README.md
└── <skill-name>/
    ├── SKILL.md              必需：frontmatter 里的 name 与目录名一致
    ├── CLAUDE.md             本 skill 的文件清单
    ├── scripts/              可选：skill 调用的脚本
    └── references/           可选：按需加载的参考资料
```

`SKILL.md` 开头必须是：

```markdown
---
name: <skill-name>
description: 做什么，以及什么时候该触发它
---
```

`description` 决定 agent 会不会用到这个 skill，要写出触发场景，不要只写名字。

## 新增一个 skill

1. 建目录 `<skill-name>/`，写好 `SKILL.md` 和 `CLAUDE.md`
2. 在根目录 `CLAUDE.md` 的 `<directory>` 和本文件的表格里各加一行
3. 提交并推送

## 装到本机

用目录联接把仓库里的 skill 挂到工具的 skills 目录下，改仓库就等于改已安装的 skill。以 Claude Code 为例，在 PowerShell 里：

```powershell
New-Item -ItemType Junction `
  -Path "$env:USERPROFILE\.claude\skills\experience-triage" `
  -Target "D:\02-codespace\agents\my-skills\experience-triage"
```

目标位置已经有同名目录时，先把旧目录移走再联接。
