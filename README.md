# X账号运营陪跑 Skill 使用说明

这是一个用于 Codex 的 X/Twitter 账号运营陪跑 Skill。它把小账号增长、内容生产、首轮互动、抱团协作和数据复盘整理成一套可重复执行的工作流。

适合用来做：

- X账号定位和增长诊断。
- 7天、14天、30天运营陪跑计划。
- 单帖、长线程、Quote、回复和私信脚本。
- 小V抱团互助群的规则和执行SOP。
- 每周数据复盘和下周实验计划。
- 面向 Premium/认证用户互动、创作者变现准备的策略设计。

## 目录结构

```text
x-account-growth-coach/
├── .gitignore
├── LICENSE
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
├── examples/
│   ├── account-audit-example.md
│   ├── seven-day-plan-example.md
│   └── support-group-sop-example.md
└── references/
    ├── account-intake.md
    ├── growth-playbook.md
    └── output-templates.md
```

### LICENSE

开源协议文件。当前使用 MIT License，方便别人 fork、修改、二次发布和集成。

### .gitignore

Git 忽略规则。用于避免把系统缓存、临时文件、日志、压缩包和本地环境文件传到仓库里。

### SKILL.md

Skill 的主入口。Codex 会根据这里的 `name` 和 `description` 判断什么时候自动调用这个 Skill。主文件只保留核心角色、工作流、输出类型和质量标准。

### README.md

给人看的详细说明。适合上传 GitHub 后作为项目首页，让别人知道这个 Skill 是什么、怎么安装、怎么提问、能输出什么。

### agents/openai.yaml

Codex UI 元数据，包括展示名称、简短说明和默认提示词。

### examples/

示例调用和示例输出。上传 GitHub 后，别人可以直接看这些文件理解 Skill 的实际运行效果。

### references/account-intake.md

账号诊断清单。用于做账号体检、增长瓶颈分析、阶段判断和评分。

### references/growth-playbook.md

增长方法论。包括不同粉丝阶段的打法、抱团互助标准、关键指标和内容角度。

### references/output-templates.md

输出模板。包括7天计划、30天冲刺、Tweet Pack、抱团SOP和数据复盘模板。

## 安装方式

把整个 `x-account-growth-coach` 文件夹放到 Codex 的 skills 目录即可。

常见位置：

```text
$CODEX_HOME/skills/x-account-growth-coach
```

如果没有设置 `CODEX_HOME`，通常可以放到：

```text
~/.codex/skills/x-account-growth-coach
```

安装后，重启或刷新 Codex 的技能环境，让它重新发现 Skill。

## 如何调用

可以显式调用：

```text
Use $x-account-growth-coach to 帮我做一个7天X账号运营计划。
```

也可以自然描述需求，Codex 应该会自动触发：

```text
我的X账号现在1300粉，曝光还可以，但涨粉慢，帮我复盘一下。
```

```text
帮我设计一个小V抱团互助群规则，要求大家每天高质量Quote，不要假互动。
```

```text
给我写20条适合AI工具号发的X帖子，要能引发收藏和转发。
```

## 推荐输入信息

想让输出更准，最好给这些信息：

```text
账号领域：
目标受众：
当前粉丝数：
是否开通Premium/认证：
最近7天或28天曝光：
最近涨粉：
表现最好的3条内容：
表现最差的3条内容：
每天可投入时间：
主要目标：
```

如果没有数据，也可以直接说：

```text
我现在没有后台数据，先按新号冷启动给我做一版。
```

## 常用请求示例

### 1. 做账号诊断

```text
Use $x-account-growth-coach to 诊断我的X账号。
领域：AI工具和个人效率。
粉丝：850。
最近28天曝光：12万。
每天发1-2条，回复10条左右。
问题：有曝光但涨粉慢，没人Quote。
请给我评分、瓶颈判断和7天修正计划。
```

适合输出：

- 当前阶段判断。
- 五项评分：定位、内容、分发、网络、复盘。
- 最大瓶颈。
- 今天就能执行的动作。
- 7天修正计划。

### 2. 做7天陪跑计划

```text
Use $x-account-growth-coach to 给我做一份7天X运营陪跑计划。
账号是中文AI自媒体，目标是涨到2000粉，并找到5个同领域抱团伙伴。
我每天能投入90分钟。
```

适合输出：

- 每天发什么。
- 回复谁、怎么回。
- Quote什么类型内容。
- 怎么找抱团伙伴。
- 每天记录哪些数据。
- 周末如何复盘。

### 3. 写帖子和长线程

```text
Use $x-account-growth-coach to 给我写15条X单帖和2条长线程。
主题：普通人如何用AI做内容副业。
风格：真实、犀利、有经验感，不要鸡汤。
目标：让人收藏、转发、评论。
```

适合输出：

- 单帖列表。
- 每条的目标受众和触发点。
- 长线程结构。
- 结尾CTA。
- 适合让伙伴Quote的角度。

### 4. 设计抱团互助群

```text
Use $x-account-growth-coach to 设计一个X小V抱团互助群SOP。
成员都是500-3000粉的中文AI账号。
目标是提高早期互动、Quote质量和Premium用户互动。
要求明确入群标准、每日流程、淘汰规则和禁止行为。
```

适合输出：

- 群目标。
- 入群门槛。
- 每日提交和互助流程。
- Quote质量标准。
- 每周共创机制。
- 数据复盘表。
- 淘汰规则。
- 禁止假互动和垃圾互动。

### 5. 做每周数据复盘

```text
Use $x-account-growth-coach to 帮我做一份周复盘。
本周发了18条，回复120条，Quote 12条。
曝光18万，新增粉丝96，转发42，收藏210。
最好的帖子是一个AI工作流清单，最差的是一条情绪吐槽。
请判断下周怎么调整。
```

适合输出：

- 本周结论。
- 哪类内容有效。
- 哪类内容该停。
- 分发动作是否有效。
- 下周加码方向。
- 下周新测试。

## 输出风格

默认使用中文。

语气要求：

- 直接。
- 具体。
- 可执行。
- 有运营感。
- 不写空泛口号。
- 不承诺保证涨粉或保证变现。

好的输出应该像这样：

```text
今天先不要写长线程。你现在最大问题不是内容深度，而是没有进入别人的分发网络。先做30条高质量回复，筛出10个同领域小V，再从里面挑3个适合Quote互推的人。
```

不好的输出是：

```text
坚持输出优质内容，保持互动，打造个人品牌。
```

## 关键原则

### 1. 内容不是唯一变量

这个 Skill 的默认判断是：X增长不是只靠内容，而是靠内容、首轮互动速度和可信分发网络共同驱动。

### 2. 抱团不是刷数据

抱团的重点是高质量二次传播，尤其是有上下文、有观点、有例子的 Quote。不要做复制粘贴式评论、无意义点赞、批量互关或任何像机器人的行为。

### 3. 首30分钟很重要

重要内容发出后，应该安排首30分钟的互动窗口，包括：

- 及时回复评论。
- 找伙伴做有质量的Quote。
- 去相关大号评论区补充观点。
- 观察初始互动是否起来。

### 4. 每周必须复盘

只发不复盘会让账号长期原地打转。每周至少看：

- 曝光。
- 转发。
- 收藏。
- Quote。
- 主页访问。
- 新增粉丝。
- 互动质量。
- Premium/认证用户互动，如果能看到。

## 适合的账号类型

- 中文X小V。
- AI工具号。
- 个人IP账号。
- 内容创业账号。
- 副业、效率、出海、产品、增长类账号。
- 想从单人发帖升级到协作增长的账号。

## 不适合的用法

不要用这个 Skill 做：

- 批量垃圾互动。
- 虚假互粉互赞。
- 平台规则规避。
- 骚扰式私信。
- 保证收益承诺。
- 政治攻击、网暴或操纵舆论。

## GitHub 上传建议

如果要把这个 Skill 上传到 GitHub，建议仓库结构保持为：

```text
x-account-growth-coach/
├── .gitignore
├── LICENSE
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
├── examples/
│   ├── account-audit-example.md
│   ├── seven-day-plan-example.md
│   └── support-group-sop-example.md
└── references/
    ├── account-intake.md
    ├── growth-playbook.md
    └── output-templates.md
```

建议仓库名：

```text
x-account-growth-coach
```

建议简介：

```text
Codex Skill for Chinese X/Twitter account growth coaching, content planning, collaboration groups, and analytics review.
```

建议标签：

```text
codex-skill
x-twitter
growth
creator-economy
content-operations
chinese
```

## 维护建议

后续可以继续补充：

- 不同领域的内容模板，比如AI工具、出海、个人成长、产品经理。
- 账号复盘案例。
- 抱团群数据表模板。
- 中文/英文双语发帖模板。
- 针对最新X规则的说明，但涉及平台规则时要定期核验。

如果 X 的创作者变现规则、Premium 权益、算法推荐机制发生变化，优先更新 `references/growth-playbook.md`，不要把过期规则写死在主 `SKILL.md`。
