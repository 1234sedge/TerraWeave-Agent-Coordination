> **V2.1 候选草案（NOT ACTIVE）**：第一阶段，只在隔离文档分支评审。正式 main 与 V1.0 仍生效；禁止依据本草案扩大权限、改主线或发布。

# 双端并行研发技术设计

## 1. 现状（已核实）
2027-01-02 阶段1只读核验：协调仓 main a6ca9a11bb98ddde0cc73e9e6f818650602a2e95；开发协调仓 main 336bad67f83ff8fb406a614d83cf3ddb65eb1b2f。两仓均公开，API /branches/main 返回 protected=false，/rulesets?includes_parents=true 返回 []；两固定main无.github/workflows目录，push和PR workflow runs无记录、combined status空（另集合接口返回400，不冒称接口读取通过）。连接账号有admin/maintain/pull/push/triage，不能由此推出不同设备独立身份/权限。允许merge/rebase/squash、未启auto_merge；正式主线可靠技术门禁**未通过**。
开发仓旧独立分支 feature/mobile-tw-auto-003-ci 固定5ddfa22e99ea284cc8cdb5026da6a35b87c6504b，有真实workflow Blob 74c59e29b51ada05a78e9e4d67a8ab6e9fd2ee41，push run 53240496501、PR run 53240501927 completed success，证明特定隔离研究CI，不代表正式main已保护/完整游戏回归。

## 2. 研发平面与集成平面分离
以下命令为经批准的阶段2方案示例，**阶段1不执行**；实际环境与仓库身份须明确。禁止对正式main或已有成果试验破坏操作。
- actor 各自拥有自己的独立 worktree 或clone、索引、独立构建缓存/测试存档。由已认可的同一固定 base SHA 创建 work/<actor>/<task>/<attempt>。禁止不同actor共享正在修改的同一目录；相同Java文件在不同worktree均可改。
- 普通非强制push；非快进失败保留自己的commit、另起分支或明确merge。禁止 force、reset/drop另一方成果或删除别人的refs；owner可以对已验完整发布流程授权，但阶段1/2禁止。
- 每一attempt唯一标识、base SHA、actor、branch、head SHA、功能契约、预计文件、依赖、测试与报告SHA、状态。独立文件登记或独立分支，不能两端同时改共享单一任务表导致丢失。任务中心可从不可变记录重建。对收件事件做repo+delivery id幂等，迟到head不覆盖更新head。自动合并不是任务锁。

## 3. 自动检测和实际合并
```bash
# 在经批准隔离integration worktree，A/B为固定真实候选SHA
git merge-base A B
git diff --name-status BASE A
git diff --name-status BASE B
git diff --unified=0 BASE A
git diff --unified=0 BASE B
# 若Git版本实际支持，先作文本合并预判
git merge-tree --write-tree A B
# 真实整合（独立候选，禁止直接在main上执行）
git switch --create integration/TASK/ATTEMPT BASE
git merge --no-ff A
git merge --no-ff B
# 冲突保留日志；不强制选择一端，可先git merge --abort保留A/B
git rev-list --parents -n 1 HEAD
git diff --check BASE HEAD
```
共同文件/hunk（包含插入锚、删除/重命名）自动提示。patch-id或规范化任务目标相似只能**提示**重复，不证明语义等价；同文件无重叠也可能语义冲突，且跨文件同一数据契约也可能冲突。须补接口/权威/单位/时空/确定性测试。对实际文本冲突，由双方比较设计和意图，在第三分支明确解决，并以可追溯parent SHA保留两端commit；不得用--ours/--theirs或自动覆盖。若合并产生冲突、测试不通过、base/head变动、权限不明，一律把该候选置HOLD标注原因，不阻塞其他正当独立工作。
实际集成合并必须记录祖先与tree，可验证A、B仍可达；不依赖branch名称判断源身份。review记录含被审head/merge tree与实际commit，若owner决定合并的精确候选变化则重新CI和审核。失败回滚从最后认可SHA新建revert候选，不倒退或删除对方历史。

## 4. 主线CI的正式目标（阶段3才配置）
必要GitHub保护：保护main/release refs/tag，限制直接push和force/deletion，必需状态检查、最新base、独立审查（旧审批提交失效）、负责人对准确SHA最终批准、无可绕过身份。两端开发分支技术权限对等，正式merge由负责人批准，不要求电脑独占权限。实际身份同账号不能区分时需可信身份/签收及最低权限实测，协议上的名字不是技术限制。无法配置或验证，维持HOLD而非削门。
建议required checks（阶段2/3确认真实命令后才配置）：
- identity-and-diff：checkout准确merge revision、核对base/heads/源锁及变更范围、真实三方结果和冲突记录，阻止陈旧/伪造报告。
- java21-build：锁定Java21及工程现有Gradle Wrapper，clean build、JAR hash、源/类来源，一致的CI退出码。
- full-regression：原有完整门禁全部执行，不删测试；实际双方意图及跨模块语义、种子/线程/冷热缓存/顺逆、真实FULL/NBT、存档重启/兼容、危险缺陷门与必要性能实测。长耗时游戏权限与环境未满足则显式未验证，不将快速CI冒充完整回归。
- independent-review/owner approval：正确绑定候选SHA、独审不由作者替代、负责人最终批准；任何变动重新检查。GitHub无法技术实现人类owner批准时不能假称硬门禁。
CI工作流提案仅在ci-proposal/内作为方案文本，不安装或触发。实际GitHub Actions需固定Actions commit SHA、最小contents:read、无生产密钥、不用pull_request_target执行不可信源，不向runner提供多余权限。测试和CI规则变更必须独立复核，不允许开发端降低门槛。证据保留运行链接、SHA、命令、退出码、日志和产物manifest，私有证据不得公开。实际规则需owner阶段3批准再配置和读回。
