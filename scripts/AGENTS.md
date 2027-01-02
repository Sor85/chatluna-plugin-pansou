# scripts 说明

适用范围：`scripts/`。同时遵守根 `AGENTS.md`。

- 脚本仅使用 Node.js 内置模块；源码目录不安装依赖、不生成锁文件。命令直接通过 `node scripts/<脚本>.mjs` 运行。
- `sync-to-v2.mjs` 单向同步到宿主 `external/pansou`，拒绝符号链接，不同步 Git、本地配置、凭据、日志、测试缓存和构建产物；宿主数据和生成目录不参与删除。
