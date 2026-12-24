# 更新日志

holtwood-projects 的组织级 `.github` 仓库，托管组织资料与社区健康文件。
格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循[语义化版本](https://semver.org/lang/zh-CN/)。

## [Unreleased]

### 修复

- 将组织默认 Issue 模板从仓库根目录 `ISSUE_TEMPLATE/` 移到 `.github/ISSUE_TEMPLATE/`；根目录模板不会被 GitHub 识别。README 补充双层 `.github` 路径说明。

### 新增

- 新增组织 profile README（profile/README.md），包含组织项目一览。
- 新增组织级社区健康文件：CODE_OF_CONDUCT、CONTRIBUTING、SECURITY、ISSUE_TEMPLATE（bug/feature 模板与 config.yml）与 PULL_REQUEST_TEMPLATE。
- 补充仓库自身的 README。

### 变更

- 组织定位由“历史项目 / 维护模式”调整为“小型产品、应用与工具”（2026-12-23）；组织主页只写类别，不列私有仓名称。
- 组织改名 `holtwood-projects`（2026-10-19）：组织主页、社区健康文件与全部链接同步新名。
- 品牌名统一为 holtwood-projects（取代早期的 build-workbench）。
- 项目一览中 webrtc-demo 更新为 webrtc-call。
- 统一 shadow-note 命名并修正事实性描述。
- CONTRIBUTING 中的组织名同步为 holtwood-projects；README 移除指向本地未公开 `AGENTS.md` 的失效引用。
- profile 项目一览标注 `chat-stash` 已归档。
