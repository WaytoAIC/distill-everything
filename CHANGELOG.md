# Changelog

## 2.0.0 — 2026-12-11

回到本意：天下武功一大抄，抄的是底层逻辑。先拆清楚，再结合自己的业务改，化为己用。

- 流程从六个阶段收成三步：拆 → 改 → 化。
- 「拆」多拆一层：除了流程和判断，还要写出一句「它是为谁的生意写的」。
- 输入从四类扩到七类：新增图片、日常工具、别人的做法、别人的成品。
- 输出列成清单：每次必有拆解图、对照表、我的版本加缺口清单；「我的版本」可落成 skill、SOP、提示词、表格模板，或一句「不值得化」。
- 产出从四个文件的目录改成一份文件。
- 去掉对其他技能的依赖，流程图默认用 mermaid。
- 删除「去哪找怎么挑」和「没有画图工具怎么办」两份参考文件，删除时间预算表和选修步骤。
- 例子换成 WaytoAIC 自己在 2026-09-16 跑过的一次。
- README 重写；上游介绍缩成「来源与致谢」。

Back to the core idea: extract the underlying logic, adapt it to your own business, make it yours. Six phases became three steps; inputs grew from four types to seven; outputs are listed explicitly; external skill dependencies were removed; the worked example is now WaytoAIC's own.

## 1.0.0 — 2026-11-10

- 基于 gmggyyds/xxoo，更名为 Distill Everything（蒸馏一切），保留上游方法、素材、案例和历史。
- 添加 WaytoAIC 品牌入口、双语安装说明、来源说明。
- 安装器支持 Codex、OpenClaw、Claude，以及 --dest、--repo、--ref；保留用户业务清单。
