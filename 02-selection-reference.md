# 选型参考（理想模型配套）

> 本文件是理想模型的配套选型参考：对架构每一部分给出「保留／补强／替换」结论、候选产品与版本、以及分歧裁断。结论来自两席独立调研（GPT 旗舰档与 Gemini 旗舰档各一席）＋互评＋架构方综合。

## 总 verdict
**架构模式合理，不需要推倒重来，也没有任何一层被两席判为「整层换产品」。** 两席独立结论一致：五层骨架与治理原则成立（Astra：有条件通过；Carbon：治理哲学与边界原则成立）。问题全部出在实现层：五处结构性硬伤（正本分裂、个人 Muse 代表身份混淆＋群限流、单点编排＋刚性时限、凭据运行时裸露＋无锁自动更新、订阅池混用）——修法都是「保留这一层、换实现或补组件」，不是换赛道。

## 逐部分选型结论（保留／补强／替换）
| 部分 | 现行选择 | 结论 | 更优/补强方案（产品与版本） | 两席关系 |
|---|---|---|---|---|
| 企业 Agent 框架 | Hermes（Nous） | **保留，不换** | Hermes 固定 release 作业务 Worker；确定性/长流程段补 **LangGraph v1** 编排 | 一致 |
| 升级机制 | 定期检查＋空闲自动更新 | **替换**（无锁追新被两席同判危险） | 发布包/镜像 SHA256 摘要锁死＋离线构建＋灰度，回归失败切回旧包（Carbon 另给 Temporal Worker Versioning 蓝绿排水） | 一致 |
| 总控/工作流引擎 | 主 Bot 单进程调度 | **补强，二选一待试点定** | **Temporal**（Carbon，持久化工作流＋超时器＋版本排水）或 **RabbitMQ 4.x quorum 队列＋事务发件箱**（Astra）。裁断：两者解决同一问题（持久受理与可靠投递），按试点任务时长分布选，不预定 | 分歧，待试点 |
| 个人侧产品 | 每人一个 Muse | **保留** | 员工端分两实例：个人实例留偏好（Open WebUI 类），企业受管实例禁共享记忆、按岗位组授权（Astra） | 基本一致 |
| 个人记忆运行时 | Muse 自带记忆 | **补强候选** | **Letta 或 Mem0**（按员工独立隔离）＋PostgreSQL RLS＋按员工向量命名空间＋租户派生密钥（Carbon）。裁断：多员工化时这是关键补强，单员工阶段不急 | Carbon 主推 |
| 企业侧跨线检索助手 | 无（靠主 Bot 汇总） | **新增候选** | **Onyx**（原 Danswer，企业 IdP/RBAC 权限同步）或 Dust.tt（Carbon）。裁断：列为可选增强，不进首批 | Carbon 主推 |
| 协作平台 | 飞书话题群 | **保留，不换**（定位按 v0.5 改为唯一前台） | 飞书自建应用改 **WebSocket 长连接**、scope 收敛（只留 send_as_bot＋group_at 只读，永禁 send_as_user 与全群监听）；零限流备选面 **Mattermost/Matrix** 自托管（Carbon） | 一致 |
| 看板/状态面 | kanban＋状态服务 | **补强** | 状态正本 PostgreSQL 16/17（两席一致）；看板产品候选 **Plane** 自托管（Carbon）或 PG 视图直出（Astra）。裁断：正本在 PG 已定，看板只是视图层，用现行 kanban 还是 Plane 属实现选择 | 分歧小 |
| 知识库 | Obsidian 类本地库 | **保留但降位**（只读/草稿/沉淀最终结论） | 状态三区迁 PG 事务表；Markdown 只经单一写入守护落盘；员工本地 Obsidian 只读浏览 | 一致 |
| 检索/向量层 | 无 | **按门槛引入** | 先 pg_trgm 词法基线；**pgvector 0.8.x** 过盲测门（Recall@10 +≥5pt、零越权）才引入（Astra）；Carbon 主张必引＋大规模上 **Qdrant**。裁断：采 Astra 的门槛制，Qdrant 只在 >10 万文档块规模再议 | 分歧，采 Astra |
| 出域管控 | 分级规则＋Bot 自觉 | **补强成硬执行器** | **OPA＋Envoy** 策略拦截（Astra）＋**Presidio** 实体脱敏（Carbon）＋**LiteLLM** 按 data_tier 硬路由：三者是同一网关的三层，合并采用 | 互补 |
| 模型网关/记账 | 多模型直连＋日志账 | **换成网关制** | **LiteLLM Proxy**（两席一致）：Virtual Key 按线/profile 发、订阅池清退、至少 2 家在册 API 互备；硬停靠 PG 预算账本预占（Astra）/LiteLLM Budget Reservation（Carbon）；高吞吐备选 **Bifrost**（Carbon） | 一致 |
| 本地推理 | Ollama 类单机 | **生产换、轻量留** | 生产多并发用 **vLLM**（两席一致，模型候选 Qwen3-8B，Astra）或 SGLang（Carbon）；单机粗活 Ollama 可留 | 一致 |
| 凭据 Vault | Vault 类保管（框架） | **定产品** | **OpenBao**（真开源分支，避 HashiCorp BSL）或 Infisical 自托管（Carbon）；Astra 给 HashiCorp Vault 动态租约。裁断：采 OpenBao（v0.5 已落），租约机制照 Astra | 分歧，采 Carbon |
| 凭据运行时注入 | 取出后进程持有 | **新增一层** | Brokered Injection：工具调用由边界代理实时取短期票据，Agent 内存零密钥；产品候选 Arcade.dev/Composio（Carbon）。裁断：方向采纳，产品候选待评测，不进首批定版 | Carbon 主推 |
| 身份 | 每 Bot 一应用、每人一身份 | **补强定产品** | **Keycloak** OIDC（Astra）＋RFC 8693 双主体（两席一致）；企业已有 IdP 时可对接 Entra 类 | 一致 |
| 评测工具 | 异构终审＋样本集 | **定产品双件套** | **Langfuse 自托管**（在线轨迹与打分，两席一致）＋**Promptfoo**（离线 CI 回归与红队门禁，Carbon） | 一致 |
| 审计证据 | events 追加＋订单日志 | **补强** | Ceph S3 Object Lock 防篡改归档（Astra）＋events 哈希链（Carbon），互补合并；删除义务与锁定冲突按脱敏摘要＋映射分存处理 | 互补 |
| 审批机制 | 双拍板冲突停手 | **补强** | 单一主签 A 角＋人类代理 B 角顺位、超时只升级人类、默认拒绝（Carbon）；异议熔断入口（两席互评后共识） | 一致 |

## 一句话版（给拍板用）
现行架构**不用换赛道**：Hermes、飞书、Obsidian、个人 Muse 四个大件全保留；要换的只有实现层——升级机制（锁版本）、记账方式（LiteLLM 网关制）、状态载体（PG 事务表）；要补的是六个组件——LangGraph/Temporal 或 RabbitMQ（二选一）、OpenBao、Presidio、Langfuse＋Promptfoo、Keycloak、vLLM。两个真分歧（工作流引擎、向量层时机）留试点实测定，不靠拍脑袋。

## 与框架正文的关系
框架正文（01）写架构规则，本文件写产品选型；冲突时规则以正文为准、产品版本以本文件为准（版本随上游发布滚动，落地前复核）。
