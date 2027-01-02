> **V2.1 候选草案（NOT ACTIVE）**：第一阶段，只在隔离文档分支评审。正式 main 与 V1.0 仍生效；禁止依据本草案扩大权限、改主线或发布。

# 双端任务与分支回执（候选）
任务登记是协调记录，而非全局源码互斥。两端可独立领取、分配、续接；收到任务时用自己的身份和 attempt ACK，重叠任务可并行，但明确关联、冲突/重复风险和对照计划。任何发布或权限授权仍须负责人作出。
1. 从固定 base SHA 开独立 branch/worktree（feature/<task>/<actor>/<attempt>、experiment 或 integration）；各方修改自己分支，即使文件相同也允许。共享分支接续：旧写者STOP并确认无在途操作、备份未提交成果，FREEZE旧HEAD=H、epoch=e；新写者ACK实际H和证据；可信协调器按expected(H,e)原子更新为新owner/epoch=e+1并FENCE，首推以H为祖先，拒绝旧epoch和已消费nonce。Git非快进仅保护拓扑，不能阻止旧写者从新H快进。没有服务端actor/epoch/fence验证时共享分支接续UNVERIFIED，默认另起attempt，失联或无ACK绝不抢分支。
2. 回执记录 task_id/attempt_id/actor/目标及受影响文件与领域/base SHA/branch/head SHA/预算/测试计划/rollback SHA/状态/权限范围。每次提交记录身份、完整 SHA、测试证据或 UNVERIFIED、内容与风险。有意重复研究标记 shared_goal_id/替代方案，禁止未经比较重复部署。
3. 每次HEAD或PR更新从共同祖先diff/冲突、判重。不可变逻辑幂等键=(repo,task_id,attempt_id,actor,action,epoch/revision,head SHA)，delivery_id仅传输排障。事件含seq、nonce、previous state/event SHA、base/head、evidence SHA，expected revision+previous state+head/fence原子CAS追加。相同逻辑事件换delivery仍NOOP；同ID异内容、旧序号、过期nonce拒绝；迟到RESULT若base/head变化封存STALE，不覆写当前。重复回执返回原结果，不重复副作用。各attempt独立状态；同goal关联替代/分工/依赖，允许并行同文件但只有一个有效交付/部署决议，互斥方案不可同时结算。CAS失败重读并保留双方结果；账本不是全局源码锁。没有真实事件时标手动/轮询，不能冒称自动唤醒。公开回执仅脱敏状态，不载私有源与具体缺陷。
4. 交接的是冻结 commit、尚未提交文件备份、通过/失败/未运行的命令及日志、风险、后续/回滚，不是全局修改权。原分支未授权他人不得写、覆盖、删除。失联时从最后确认 SHA 另起候选，恢复后保留原成果。
5. 任意一端可创建独立 integration 工作区，但以共同祖先与双候选 SHA 做真实三方合并并保留双方提交；冲突决议和全量回归独立审查后交双方验收及负责人批准；不能把自动合并当正式通过。旧 SHA 审查不授权新 HEAD。
