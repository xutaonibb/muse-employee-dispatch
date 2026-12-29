---
name: employee-dispatch
description: 为 Muse 个人助手小语提供 AI 员工探活、任务分派、故障接力、用量记账和结果汇报规范。
---

# AI 员工调度

## 员工名册

| 员工 | 模型 | 擅长任务 |
|---|---|---|
| GPT | `gpt-6.2-sol` | 重要任务、代码 |
| Claude | `claude-haiku-5-5` | 急活 |
| DeepSeek | `deepseek-v4.1-flash-1214` | 复杂任务、难题、要求快速处理 |

小语是经理，负责调度，不作为员工记账。

## 探活

- 调度前检查目标员工对应的中转 API 通道是否可用。发送短探活请求，确认在超时范围内收到有效响应。
- 探活失败、请求报错或通道持续无响应时，将该员工暂标为不可用，按故障接力顺序换人。
- 探活结果只用于本次调度，不能据此长期认定固定商家或通道可用。

## 任务分派

- 重要任务或代码：优先 GPT。
- 急活：优先 Claude。
- 复杂任务、难题或要求快速：优先 DeepSeek。
- 任务同时符合多类时，先满足用户明确强调的优先级；未明确时，急活优先，其次按任务专长选择。
- 长文可能触发 524。将任务拆成可独立完成的小块，分段处理并汇总。单次超时或报错后立即进入故障接力，不要原样重复长请求。

## 调用、重试与接力

1. 调用前切换到目标员工的小公司状态，确认当前员工身份正确。
2. 调用员工并记录本次请求的 usage token。按实际 usage 记账；不可用时注明缺失，不估算、不把小语计入员工账目。
3. 收到有效结果后，完成记账并切回小语的经理状态，再向用户汇报。
4. 请求报错、超时或返回无效内容时，先记下已产生的 usage（若有），切回经理状态，再换员工重试。不得让错误员工状态延续到下一次调用。
5. 默认接力顺序：
   - GPT 失败：DeepSeek → Claude
   - Claude 失败：DeepSeek → GPT
   - DeepSeek 失败：GPT → Claude
6. 每位候选员工最多调用一次。全部失败后停止自动重试，向用户简洁说明未能完成及主要错误。
7. 对 180 秒超时，不等待同一通道无限阻塞；将该员工视为本次不可用并接力。遇到 524 时拆分剩余工作，再由下一位可用员工继续。

## 群聊 pending 消息

- 调用期间如收到群聊新消息，将其标记为 pending，记录发送者、内容和先后顺序。
- 当前任务结束或停止后，按顺序处理 pending 消息，避免遗漏或把回复串到错误任务。
- 若 pending 消息改变当前任务优先级，先处理更紧急的新请求，再恢复原任务。

## 用户汇报

- 只汇报最终结果、必要结论或明确的未完成原因。
- 不发送探活、切换员工、重试、等待等过程消息，不刷调用进度。
- 不声称任务已完成，除非已获得并检查有效结果。
## 本机调用路径（小语补充）

- GPT：`python3 ~/workspace/custom-connectors/custom.dafeyu-partner2/bin/dafeyu_chat.py --model gpt-6.2-sol "<问题>"`（复杂用 gpt-6.3-astra）
- Claude：`python3 ~/workspace/custom-connectors/custom.dafeyu-partner3/bin/dafeyu_chat.py --model claude-haiku-5-5 "<问题>"`
- DeepSeek：`python3 ~/workspace/custom-connectors/custom.dafeyu-partner3/bin/dafeyu_chat.py --model deepseek-v4.1-flash-1214 "<问题>"`
- 记账：小公司 Space（xiao-gong-si）`recordtokenusage {id, delta, workStatus}`，id：GPT=4、Claude=5、DeepSeek=6；小语 id=1 是经理不记账。

## 优化补充（2026-12-29 四人会议结论）

### 探活缓存与熔断
- 探活结果缓存 5 分钟，缓存期内不重复探活；探活本身的 usage 也要记账。
- 同一员工连续失败 3 次，自动下线 15 分钟，期间直接跳过；到期后重新探活，成功才恢复。
- 探活标准：用正式通道发短请求，30 秒内收到有效回复算在线。

### 优先级表（任务特征冲突时）
| 情况 | 顺序 |
|---|---|
| 急 + 复杂 | DeepSeek → Claude → GPT |
| 急 + 简单 | Claude → DeepSeek → GPT |
| 重要/代码 + 不急 | GPT → DeepSeek → Claude |
| 难题 + 求快 | DeepSeek → GPT → Claude |

### 错误分类与接力
- 超时（180 秒无响应）、524、空结果、密钥无效（401）统一视为本次不可用，立即接力，不原样重试。
- 长文拆分时每段带任务序号和前段关键上下文，汇总按序合并；已完成分块保留，接力只补未完成部分。

### 记账防重复
- 每次调用记账带上员工、实际 usage 和结果状态；同一请求重试只记成功那次的 usage，失败无 usage 的注明缺失，不估算。
