# align

## English

A lightweight Agent Skill for reaching shared understanding before execution.

`align` helps an agent:

- restate the user's current intent;
- surface missing context, risks, alternatives, and boundaries;
- ask one focused question at a time;
- distinguish confirmed requirements from suggestions and assumptions;
- converge on a concise execution summary;
- wait for explicit confirmation before consequential action.

### Installation

Copy `SKILL.md` into the `align` skill directory used by the Agent runtime, or package the repository using that runtime's skill tooling.

### Scope

`align` is a pre-execution alignment skill. It does not replace product shaping, requirements writing, decomposition, implementation, or review skills. Its job is to establish enough shared understanding and authorization before those activities begin.

## 中文

`align` 是一个在执行前帮助 AI 与用户建立共识的轻量级 Agent Skill。

它帮助 AI：

- 复述用户当前的想法和目标；
- 主动发现缺失信息、风险、替代方案和边界；
- 每次只提出一个关键问题；
- 区分用户已确认的需求、AI 建议和工作假设；
- 收束为简明的执行摘要；
- 在产生后果性影响前等待用户明确确认。

### 安装

将 `SKILL.md` 复制到 Agent runtime 使用的 `align` 技能目录，或使用对应 runtime 的技能工具打包本仓库。

### 范围

`align` 负责执行前的想法对齐，不替代产品构思、需求编写、功能拆解、开发实现或审查技能。它的作用是在这些工作开始前建立足够清晰的共识和授权边界。

## Files

- [`SKILL.md`](SKILL.md) — English version
- [`SKILL.zh-CN.md`](SKILL.zh-CN.md) — Chinese version
- [`LICENSE`](LICENSE) — MIT License

## License / 许可证

MIT. See [LICENSE](LICENSE). 详见 [LICENSE](LICENSE)。

## Author / 作者

`autumnseasonism`
