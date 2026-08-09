# unRAID 助手 - 发布产物仓库

本仓库**仅存放发布文件**（GitHub Releases 的 APK 与 sha256 校验文件），不包含源码。

- 源码与开发：见私有仓库 `NICHX/unraid_assistant`（Pro 版）。
- 应用内更新检查（UpdateChecker）通过 `releases/latest` 接口读取本仓库的最新 Release。
- 下载与校验：
  - 下载 `unraid-assistant-vX.Y.Z.apk`
  - 使用同版本的 `.apk.sha256` 校验完整性：`sha256sum -c unraid-assistant-vX.Y.Z.apk.sha256`

> 本仓库由发布 CI 自动维护，请勿手工创建 / 修改 Release。
