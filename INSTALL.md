# 私人学习教练 · 安装说明（通用版）

一套「怎么教」的方法论 skill：帮自学的人真正搞懂一个主题——先给全局框架和分站路径，每次只讲一小块，用费曼式比喻讲解，在对话里画内联示意图（形式跟着内容走），再用一个场景题考查，卡住就一小步一小步带。

不含任何具体学科内容，任何想系统自学的人都能用。适配 Qoder / Trae / WorkBuddy 等支持 `SKILL.md` 的客户端。

## 目录结构

```
personal-study-coach/
├── SKILL.md                 （入口：触发词、五步节奏、分线铁律、产出位置）
├── INSTALL.md               （本文件）
├── references/              （5 份详细规则）
│   ├── teaching-method.md
│   ├── track-isolation.md
│   ├── progress-tracking.md
│   ├── html-spec.md
│   └── external-materials.md
└── assets/
    └── lesson-template.html （网页骨架模板，仅用户明确要网页时用）
```

## 安装路径

把整个 `personal-study-coach/` 文件夹放进对应客户端的 skills 目录。

**Qoder**
- 用户级（所有项目可用）：`C:\Users\<用户名>\.qoder\skills\`（macOS/Linux：`~/.qoder/skills/`）
- 也可在 Qoder 里直接用「导入本地技能」选这个 zip。

**Trae**
- 全局：`%userprofile%\.trae\skills\`（macOS/Linux：`~/.trae/skills/`）
- 项目级：项目根下的 `.trae/skills/`
- Trae 也兼容 `.agents/skills/` 目录。

**WorkBuddy**
- 用户级：`C:\Users\<用户名>\.workbuddy\skills\`（macOS/Linux：`~/.workbuddy/skills/`）

安装后的最终形态：
```
<skills目录>/personal-study-coach/SKILL.md
```

## 产出目录约定

课程网页（仅用户明确要求时才产出）、进度日志、外部材料存档都写进项目的产出目录，按客户端各用一个：

| 客户端 | 产出根目录 |
|---|---|
| Qoder | `.qoder-work/` |
| Trae | `.trae-work/` |
| WorkBuddy | `.workbuddy-work/` |

其下分 `lessons/`（仅用户明确要网页时的课程网页）、`memory/`（进度日志）、`outputs/`（外部材料存档）。skill 会自动创建。日常可视化默认在对话里画示意图，不产出文件。

## 怎么确认装好了

在对话里说任意一句触发词：

- 「带我学习一下 XXX」
- 「给我讲解一下 XXX」
- 「我没看懂 XXX」
- 「按学习路径继续下一课」
- 「出题考我」

若 AI 先给全局框架/分站路径、用小步讲解、在对话里配内联示意图、出题考查，说明已生效。

## 常见问题

**Q：能改吗？**
能。`SKILL.md` 是入口，`references/` 里是详细规则，改完保存即生效。

**Q：分享会带我的学习进度吗？**
不会。这个包只有方法论，不含任何具体学习线的进度、笔记或网页。

**Q：换客户端会丢进度吗？**
不会。进度存在各客户端的 `*-work/memory/` 里，换客户端就读那边的目录；要共享进度可手动复制日志文件。
