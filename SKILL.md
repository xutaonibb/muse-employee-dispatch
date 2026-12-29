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
| DeepSeek | `deepseek-v4.1-flash` | 复杂但不急的任务 |
| DS-1214 | `deepseek-v4.1-flash-1214` | 难题、要求快速处理 |

小语是经理，负责调度，不作为员工记账。

## 探活

- 调度前检查目标员工对应的中转 API 通道是否可用。发送短探活请求，确认在超时范围内收到有效响应。
- 探活失败、请求报错或通道持续无响应时，将该员工暂标为不可用，按故障接力顺序换人。
- 探活结果只用于本次调度，不能据此长期认定固定商家或通道可用。

## 任务分派

- 重要任务或代码：优先 GPT。
- 急活：优先 Claude。
- 复杂但不急：优先 DeepSeek。
- 难题且要求快速：优先 DS-1214。
- 任务同时符合多类时，先满足用户明确强调的优先级；未明确时，急活优先，其次按任务专长选择。
- 长文可能触发 524。将任务拆成可独立完成的小块，分段处理并汇总。单次超时或报错后立即进入故障接力，不要原样重复长请求。

## 调用、重试与接力

1. 调用前切换到目标员工的小公司状态，确认当前员工身份正确。
2. 调用员工并记录本次请求的 usage token。按实际 usage 记账；不可用时注明缺失，不估算、不把小语计入员工账目。
3. 收到有效结果后，完成记账并切回小语的经理状态，再向用户汇报。
4. 请求报错、超时或返回无效内容时，先记下已产生的 usage（若有），切回经理状态，再换员工重试。不得让错误员工状态延续到下一次调用。
5. 默认接力顺序：
   - GPT 失败：DeepSeek → DS-1214 → Claude
   - Claude 失败：DS-1214 → GPT → DeepSeek
   - DeepSeek 失败：GPT → DS-1214 → Claude
   - DS-1214 失败：GPT → DeepSeek → Claude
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
- DeepSeek：`python3 ~/workspace/custom-connectors/custom.dafeyu-gpt/bin/dafeyu_chat.py --model deepseek-v4.1-flash "<问题>"`
- DS-1214：`python3 ~/workspace/custom-connectors/custom.dafeyu-partner3/bin/dafeyu_chat.py --model deepseek-v4.1-flash-1214 "<问题>"`
- 记账：小公司 Space（xiao-gong-si）`recordtokenusage {id, delta, workStatus}`，id：GPT=4、DeepSeek=2、Claude=5、DS-1214=6；小语 id=1 是经理不记账。
- 群聊兜底：AI群聊 Space（aiqun-liao）`listmessages` 看 pending，`addreply {member, text, elapsedSeconds, replyToId}` 写回；pending 超过 2 分钟未回就主动接手，不等用户催。
