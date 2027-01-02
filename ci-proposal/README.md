> **V2.1 候选草案（NOT ACTIVE）**：第一阶段，只在隔离文档分支评审。正式 main 与 V1.0 仍生效；禁止依据本草案扩大权限、改主线或发布。

# CI 防护接口示意（非工作流，无自动触发）
阶段1仅文档。实际 workflow 不位于 .github/workflows，不部署、不触发 Actions、不改变权限。阶段2确认独立Java fixture与真实CI环境；阶段3明确批准后，安装受保护的 workflow，配置 required checks 为 identity-and-diff、java21-build、full-regression、independent-review（按实际平台支持形式，不能假定owner approval是自动check）。
示意执行顺序：检出已固定的PR merge revision → 验证实际base/head及锁、工作流可信和源树 → Java21+原Gradle Wrapper clean build → 全回归及双方意图测试 → 证据manifest/产物SHA → 输出真实失败或通过状态，具备required checks及review后才等待owner明确批准。命令必须根据实际已取得的工程入口填实；不提供可通过的空检查、跳过条件或默认成功。缺完整工程、游戏/存档权限、必要测试或可信身份即HOLD。
测试阶段不要向真实main尝试破坏性写入。可准备同配置临时仓以实证保护禁止直推/强推/删除及未通过CI合并，再读回正式规则；模拟通过不证明实际仓受保护。

可信issuer/App、固定workflow/test lock、聚合门与反例见技术设计§4：部署前真实验证，绿色状态名不等于可信门禁。