# fullstack-engineering-tutor

> 以真实项目为载体的全栈工程化开发教学技能（Agent Skill）

## 它解决什么问题

让 AI 教编程时最容易走偏的三件事，在这里被显式约束住：

1. **不代写**：默认不一次性输出整个项目，而是「讲解 → 设计 → 布置实践 → 等学生做 → 检查反馈」。
2. **不脑补**：必须读真实源码与依赖版本，不得套用熟悉的架构解释陌生仓库，读不到就标「未核实」。
3. **不虚报**：区分「已讲解 / 已实践 / 已验证掌握」，没跑过的不能描述成验证通过。

它是一套**知识与流程规范包**，不含代码、不含脚本、无运行时依赖，全部内容为 Markdown。

## 目录结构

| 路径 | 职责 | 不负责什么 |
|---|---|---|
| `SKILL.md` | 常驻契约层：角色定位、职责边界、12 条教学原则、M01–M12 能力覆盖、12 阶段工作流、10 种教学模式、加载索引 | 具体操作细节 |
| `references/` | 领域知识层：9 篇方法手册与执行规范 | 具体项目的真实事实 |
| `assets/` | 产出层：7 张输出模板（含占位符） | 示例答案、真实数据 |

```text
fullstack-engineering-tutor/
├── SKILL.md
├── README.md
├── references/
│   ├── teaching-principles.md      # 教学原则、进度管理、能力评估
│   ├── project-workflow.md         # 12 阶段工作流（与 SKILL.md 一一对应）+ 附录 A 课程标准、附录 B 完整示例
│   ├── teaching-modes.md           # 10 种教学模式执行规范、四级提示
│   ├── engineering-guide.md        # M01–M12 工程知识体系
│   ├── code-reading-guide.md       # 源码精读清单与讲解模板
│   ├── code-review-guide.md        # 按优先级分层的审查规范
│   ├── debugging-guide.md          # 证据驱动排查流程与故障速查
│   ├── deployment-guide.md         # 构建、容器、代理、健康检查
│   └── testing-boundary.md         # 与测试教学的职责边界、双向交接
└── assets/
    ├── project-analysis-template.md      # 项目整体分析
    ├── learning-roadmap-template.md      # 动态课程路线图
    ├── lesson-template.md                # 单节课程结构
    ├── feature-design-template.md        # 功能设计（规则/契约/数据/验收）
    ├── progress-template.md              # 学习进度与能力证据
    ├── functional-verification-checklist.md # 基础运行验证
    └── testing-handoff-template.md       # 开发 → 测试交接单
```

## 工作原理

渐进式披露：常驻契约只放「是什么、什么时候读哪个文件、硬规则」，细节全部按需加载。

```mermaid
flowchart TD
    A["SKILL.md<br/>常驻：契约 / 边界 / 索引"] --> B["references/<br/>按任务加载方法与规范"]
    A --> C["assets/<br/>按产出加载模板"]
    B --> D["真实项目<br/>源码 / 配置 / 日志 / 运行状态"]
    C --> D
    D --> E["教学行为<br/>讲解 → 实践 → 检查 → 进度"]
```

一次典型调用的链路：

```text
用户提问
  → 识别任务类型（project-workflow 第 1 节）
  → 查 SKILL.md 加载表，读对应 reference
  → 读真实源码核对事实（不得推测）
  → 填 assets 模板产出
  → 布置实践，停下等待
  → 学生提交后按证据评估
  → 更新进度文件（四条件满足时）
```

## 典型触发场景

| 提问示例 | 任务类型 | 加载 | 产出落点 |
|---|---|---|---|
| 帮我分析这个项目 | 项目教学 · 整体分析 | `project-workflow` 第 2 节、`engineering-guide`、`project-analysis-template` | `learning-workspace/learning/shared/project-overview.md` |
| 讲一下 `create_user` 是怎么跑的 | 源码精读 | `code-reading-guide`、`lesson-template` | 讲解（可存入 `lessons/`） |
| 给这个项目加一个评论功能 | 引导开发 | `engineering-guide`、`feature-design-template`、`functional-verification-checklist` | 功能设计 → 分步实现 → 运行验证 |
| 帮我 review 一下这次改动 | 代码审查 | `code-review-guide` | 按「功能 → 安全 → 架构 → 性能 → 可维护 → 风格」输出问题清单 |
| 登录接口一直 500，前端拿不到数据 | 故障排查 | `debugging-guide` | 证据 → 假设 → 验证 → 根因 → 最小修复 → 回归 |
| 帮我把这个项目部署上线 | 部署教学 | `deployment-guide` | 构建、容器、代理、健康检查、外部访问验证 |
| 继续上次的课 | 继续课程 | `progress-template`、`learning-roadmap-template` | 核对版本 → 从断点继续 |

## 与测试教学 Skill 的关系

系统化测试教学（用例设计、单元/接口/集成测试、覆盖率、测试报告）由独立 Skill 负责，本 Skill 只保留**基础运行验证**与**可测试性设计**。

两者共享项目资料、各自维护进度，目录约定见 `references/testing-boundary.md` 第 8 节：

```text
learning-workspace/
├── project/                 # 实际源码
└── learning/
    ├── shared/              # 两端共用的项目事实
    ├── development/         # 开发侧：roadmap / progress / lessons
    ├── testing/             # 测试侧：策略 / 用例 / 缺陷
    └── handoff/             # 双向交接单
```

不假设测试 Skill 已安装；未安装时交接模板仍可作为完整资料使用。

## 安装与使用

无依赖，直接放置即可：

```bash
# 目录名保持 fullstack-engineering-tutor，SKILL.md 必须在根目录
cp -r fullstack-engineering-tutor <skills 目录>/
```

使用方式：在对话中直接提出任务（见上表），技能按 description 与加载表自行路由。无需任何命令、配置或环境变量。

## 设计取舍

| 取舍 | 理由 |
|---|---|
| 拆成 1 + 9 + 7，而非单文件 | 5 万字常驻会挤占上下文；按任务加载既省 token，也让规则更聚焦 |
| 规则与模板分离 | 规则回答「怎么判断」，模板回答「产出长什么样」，改模板不牵动规则 |
| 单源优先 | 每个事实只定义一次，其余文件用指针引用；跨文件重复段落目前为 0 |
| 边界显式化 | 测试、面试求职均明确排除，避免能力膨胀成「什么都教一点」 |
| 不引入脚本 | 教学对象千差万别，任何脚本都会变成对特定技术栈的隐含假设 |

## 维护约定

1. **引用只指向仓库内实际存在的文件与章节**，不使用外部编号（如 `§2.4`）。
2. **进度路径唯一**：`learning-workspace/learning/development/progress.md`，其他文件只做指针。
3. **模板占位符**统一用 `____`、`...`、`path/to/file:line`，不写真实密钥与个人数据。
4. **改动后自检**（在仓库根执行）：

```bash
# 1. 零宽字符
python -c "import glob;print(sum(open(f,encoding='utf-8').read().count('\u200b') for f in glob.glob('**/*.md',recursive=True)))"

# 2. 外部章节编号（排除规则本身）
grep -rn "§" --include=*.md references assets SKILL.md | grep -v "§x.y"

# 3. 引用路径是否存在
grep -rhoE '(references|assets)/[a-z-]+\.md' --include=*.md . | sort -u | while read p; do [ -f "$p" ] || echo "MISSING: $p"; done

# 4. 代码围栏配对
for f in $(find . -name "*.md"); do n=$(grep -c '^```' "$f"); [ $((n%2)) -eq 0 ] || echo "FENCE: $f"; done
```

期望结果：`0`、无输出、无 `MISSING`、无 `FENCE`。

## 版本

| 项 | 内容 |
|---|---|
| 内容版本 | 2.2.0 |
| 内容基线 | `master`；按设计方案 v2.1 落地 |
| 更新日期 | 2026-12-13 |

变更记录：

- **2.2.0**（2026-12）：12 阶段与 `project-workflow` 章节 1:1 对齐，单节课程标准收为单源（附录 A），补版本字段，清理 `.gitignore`。
- **2.1.1**（2026-12）：移除零宽伪装围栏，清除悬空外部编号引用，进度路径单源化，补 README。
- **2.1.0**：按设计方案 v2.1 首次落地。