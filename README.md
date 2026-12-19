# 苗肖 · AI Agent 开发

安徽大学（211）互联网金融本科，2028 届。关注大模型工具调用、任务规划和结果校验，正在寻找 AI Agent / 大模型应用开发实习机会，可连续实习 6 个月以上。

## 项目

### [TravelMind · 智能旅行规划 Agent](https://github.com/nz0392545-prog/travelmind-agent)

根据目的地、日期、人数与预算生成 1 至 7 天的自由行计划。通过高德地图 MCP 获取候选地点，由模型安排游览顺序，再用程序核对开放时段、转场时间与全团费用。行程冲突时，将具体原因反馈给模型重排一次。

- **工具与输出约束** — 限定 9 个高德只读工具，让模型按候选编号输出 JSON，再从查询结果中读取地点名称与地址。
- **容错与评测** — 在 5 个城市的 30 组模拟测试中，返回的行程从 25 份增至 30 份，其中 10 份标注了缺失的天气或路线信息。测试结果用于验证固定场景中的处理逻辑。
- **事实核验与成本控制** — 从匹配日期的昼夜预报生成天气提醒，限制模型轮次和工具调用量，相同会话可复用 5 分钟内的行程。

Python · 通义千问 · LangChain MCP Adapters · HTTPX · Streamlit · SQLite

[运行与演示](https://github.com/nz0392545-prog/travelmind-agent#readme) · [Agent 实现](https://github.com/nz0392545-prog/travelmind-agent/blob/main/agents/planner.py) · [校验与重规划](https://github.com/nz0392545-prog/travelmind-agent/blob/main/harness.py) · [89 项自动化测试与模拟评测记录](https://github.com/nz0392545-prog/travelmind-agent/blob/main/RESULTS.md)

### [FinFlow · 企业费用报销与预算管理](https://github.com/nz0392545-prog/finflow)

结合互联网金融专业中的预算控制和内部控制场景，基于 ELADMIN 二次开发费用管理模块，覆盖预算预占、两级审批、票据去重、对账与月结。

- **预算与并发** — 使用条件更新和事务控制预算占用。在 1,000 元预算下并发提交 20 笔各 100 元的申请，10 笔成功，未超支。
- **幂等与审批** — 通过请求唯一键、票号约束及行锁处理重复申请和并发复核，同一单据并发复核 10 次只入账一次。
- **对账与验证** — 按部门和月份交叉核对预算、流水与报销单，异常账期禁止月结。同一批 17 项数据库业务测试在 H2 和 MariaDB 上通过。

Java · Spring Boot · Spring Security · Spring JDBC · MariaDB · Vue 3 · JUnit 5

[项目与上游归属](https://github.com/nz0392545-prog/finflow#readme) · [业务服务](https://github.com/nz0392545-prog/finflow/tree/main/eladmin/eladmin-system/src/main/java/vip/eladmin/system/finflow) · [测试记录](https://github.com/nz0392545-prog/finflow/tree/main/docs/verification)

## 开发方式

使用 Codex 辅助拆解需求、定位接口异常和编写测试，将业务规则转为可复现的用例。通过 unittest、JUnit 和 Playwright 核对代码行为，记录外部服务模拟与实际运行之间的区别。

## 当前关注

- 规划 Agent 与程序执行工具的职责划分
- 上下文筛选、结构化输出、校验与纠错
- 工具超时恢复、调用配额与成本控制
- 可复现评测、请求追踪和回归测试
