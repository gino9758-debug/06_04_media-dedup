# media-dedup

影音盘点和去重 - 06_04_media-dedup（精确与相似去重、垃圾清理、配对清单）

## 这个技能做什么

影音资料盘点与去重。负责主库健康盘点（目录统计、00_待整理清零核验）、精确去重（同轨同哈希）、相似去重（连拍/微差异）、双轨制规则执行、删除配对清单与回收站管理、垃圾清理（AppleDouble ._ 文件、restored 残留、残缺 CSV、弃用模型）。

## 什么时候会触发

- 去重
- 查重
- 盘点
- 重复文件
- 配对清单
- 保留/删除清单
- 回收站
- 清理垃圾
- ._ 文件
- 相似照片
- 连拍去重
- 目录健康检查

## 安装

把本仓库整个目录放进你的 agent 技能目录（agent 读取 `SKILL.md` 的目录）：

```
<你的技能目录>/
└── media-dedup/
    ├── SKILL.md
    └── ...
```

常见位置：Claude Code 的 `~/.claude/skills/`，豆包 Agent 模式的 `.user_skills/`。放好后重开一轮对话即可被识别。

## 目录结构

```
media-dedup/
  ├── references/
  │   └── dedup-rules.md
  ├── .gitignore
  ├── LICENSE
  ├── README.md
  ├── SKILL.md
  └── repo-name.txt
```

## 说明

- `references/`：细则与模板，`SKILL.md` 会按需引用。

## 使用

不需要记命令：在对话里描述任务，agent 命中 `SKILL.md` 里的触发条件后会自动按其中流程执行。
也可以直接点名使用本技能。

## 许可

MIT
