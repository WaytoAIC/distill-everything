## 🚀 Way to AIC | 通往 AI 电商之路
---
### 🌐 官网 Website
- https://waytoaic.com
- https://www.waytoaic.com
---

### 👥 社群招募 Community
`Way to AIC 社群招募 | WaytoAIC.com`

<p align="center">
  <img src="https://github.com/user-attachments/assets/d9f8bbf4-2056-4780-975d-86c885b52bab" width="70%">
</p>

---

### 📣 公众号 WeChat Official Account
`维正 WaytoAIC`

<p align="center">
  <img src="https://github.com/user-attachments/assets/71c71a5c-e68a-4f30-9afb-f2b056619991" width="300">
</p>

---

### 🧠 知识星球 Xiaozhixing
`AI电商之路 WaytoAIC`

<p align="center">
  <img src="https://github.com/user-attachments/assets/9eccef07-0e84-45a7-a415-affcb18c928d" width="200">
  <img src="https://github.com/user-attachments/assets/4e99fbc3-1981-4fee-b113-c9821141102d" width="400">
</p>

---

### 🧩 About Way to AIC

**AIC = AI Commerce**

在 AI 重塑商业的时代，我们希望和每一个拥抱 AI 的卖家：

- 找到场景
- 定义问题
- 积累能力
- 设计系统

共同通往 AI 电商之路。

> Way to AIC 不是教学，不是工具，
> 而是一条所有电商人共同走的进化之路。

### WaytoAIC 理念 | Principles

| 中文 | English |
|---|---|
| 场景先于方法 | Context before method |
| AI 的价值来自真实业务场景，而不是技术本身。 | AI creates value through real business contexts, not through technology alone. |
| 问题先于答案 | Problem before answer |
| 定义问题，比拥有工具更重要。 | Defining the problem matters more than collecting tools. |
| 系统胜过技巧 | System over tricks |
| 技巧是术，系统才是道，决定卖家的上限。 | Tricks are tactical; systems define long-term leverage and ceiling. |
| 共创优于独行 | Co-creation over solo progress |
| 我们相信，真正的进化发生在共同探索的过程中。 | Real evolution happens through shared exploration. |

---

# Distill Everything · 蒸馏一切

**天下武功一大抄，抄的是底层逻辑。**

别人的 skill，你直接拿过来用不了。别人的方法，你也没办法原样复刻。
它们是为别人的生意写的。所以只有一条路：

> **先拆清楚，再结合自己的业务改，化为己用。**

蒸馏一切把这条路做成了一个 skill，三步：

| | 做什么 | 谁来做 |
|---|---|---|
| **拆** | 拆到底层逻辑：流程怎么走、藏了哪些判断、它默认了一门什么样的生意 | AI |
| **改** | 逐环拿你自己的业务去对：沿用、改、删 | **你**，AI 只能起头 |
| **化** | 合成你自己的版本，落成能直接用的东西 | AI 执笔，你校正 |

## 输入：什么都可以

| 输入 | 例子 |
|---|---|
| 技能 / 代码 | skill、GitHub 仓、脚本、提示词 |
| 文字 | 文章、公众号、PDF、书、课件 |
| 视频 / 音频 | 课程、直播回放、播客 |
| 图片 | 截图、长图、海报、别人的流程图 |
| 日常工具 | 一个软件、网站、插件、表格模板、别人搭的工作台 |
| 别人的做法 | 口述、聊天记录、会议纪要 |
| 别人的成品 | 一条爆款视频、一个商品页、一份报告 |

不管进来的是什么，先变成能读的文字。读不到的部分写明没读到，不猜。

## 输出：跑完手上有什么

每次必有三样，写在同一份文件里：

1. **拆解图**：流程图 + 藏着的判断 + 一句「它是为谁的生意写的」
2. **对照表**：逐环的沿用 / 改 / 删
3. **我的版本** + **还缺什么**清单

「我的版本」落成什么，看你要拿它干嘛：一个自己的 skill、一份 SOP 或检查清单、一段提示词、一张表格模板。
对下来大部分要删，就写一句「不值得化」和理由，这也是合格的产出。

## 安装 / Install

```bash
git clone https://github.com/WaytoAIC/distill-everything.git
cd distill-everything
./install.sh --target claude     # Claude Code
./install.sh --target codex      # Codex（不带参数时的默认值）
./install.sh --target openclaw   # OpenClaw
```

装完重新加载 Agent 的技能，然后直接说：

> 用蒸馏一切拆一下 `github.com/xxx/yyy`，看能不能用到我们的选品上
>
> 这个视频讲的方法，对我们有用吗
>
> 这张截图里的流程，改成我们自己的版本

首次安装会生成一份你自己的业务环节清单 `references/business-rings.md`。它只留在你本机，更新时不会被覆盖。

The skill instructions are in Chinese. Give it anything someone else made (a skill, repo, article, video, image, tool, or finished work); it extracts the underlying logic, you check each step against your own business, and it helps you turn the result into your own version.

## 一个真实例子

2026-09-16，我们拆了一个开源的评论分析 skill（当天 125 star，正文 139 行）。

- **拆**：10 个小标题拆出 6 步。它默认「你手里有一批评论，要的是一份面面俱到的报告」。
- **改**：6 环全部要改，没有一环能原样沿用。能留下的只有底层机制：分批落盘、统计交给程序算。
- **化**：我们自己的方法是先判断评论可不可信，再按人群、场景、需求、解决方案去拆，找到真问题才动手。合成之后，固定 15 章的报告变成了五类决策卡，最后落成一个自己的 skill。

它没写错什么。它要的是一份报告，我们要的是下一步改什么。

## 2.0 改了什么

1.0 是上游原版加了品牌和安装脚本。2.0 把流程从六个阶段收成三步，输入从四类扩到七类，输出列成一张清单，去掉了对其他技能的依赖，例子换成了我们自己跑过的。详见 [CHANGELOG.md](CHANGELOG.md)。

## 来源与致谢

本项目源自 [gmggyyds/xxoo](https://github.com/gmggyyds/xxoo)（吸星大法）。「拆完必须拿自己的业务逐环去对」这个核心想法，以及「抄错的地方通常不在它怎么干活，而在它认为该拿什么进来」这句话，都来自原作者。上游的 Git 历史和配图保留在本仓，来源与许可状态见 [UPSTREAM.md](UPSTREAM.md)。

名字的由来也是原作者讲的：金庸写过两门吸别人内力的功夫，吸星大法吸进来化不掉，各家真气在体内打架；北冥神功能化，吸进来的就成了自己的。收藏了一堆 skill 却一个没用起来，就是吸而不化。

<div align="center">
<img src="./story.gif" alt="吸星大法 vs 北冥神功（原作者配图）" width="100%">
</div>
