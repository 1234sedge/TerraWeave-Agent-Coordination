# 工程基线
Minecraft Java 1.21.1 · NeoForge 21.1.268 · Java 21。优先使用工程自带 Gradle Wrapper，记录实际命令、环境、退出码和产物。研究核心与游戏集成分别验收。

高内聚、低耦合，重构与行为修改分开提交。禁止删除失败测试、全局平滑掩盖错误或只调黄金种子。重大地形、水文、侵蚀和沉积调整前记录回滚点。每轮最多三个种子，性能只跑一轮一个种子。

每轮复查并更新工程内 AGENTS.md、AGENT-PROMPT.zh-CN.md、LESSONS-AND-CAUTIONS.md、PROMPT-CHANGELOG.md，保留原工程细则。工程交付包控制在 5 MB 以内，包含可构建源码、Wrapper、适用的 JAR、测试与接力资料，排除缓存和存档。
