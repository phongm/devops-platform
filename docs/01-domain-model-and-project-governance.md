# 第 1 章：项目领域模型与治理

## 1. 问题场景

平台不是“把 YAML 放进 GitLab”。它需要回答某个制品属于哪个项目、谁能修改流水线、部署到了哪里、谁批准以及如何停止风险变更。

## 2. 核心模型

```mermaid
erDiagram
    PROJECT ||--o{ REPOSITORY : owns
    PROJECT ||--o{ PIPELINE : defines
    PIPELINE ||--o{ PIPELINE_RUN : executes
    PIPELINE_RUN ||--o{ ARTIFACT : produces
    PROJECT ||--o{ ENVIRONMENT : targets
    ARTIFACT ||--o{ DEPLOYMENT : releases_as
    ENVIRONMENT ||--o{ DEPLOYMENT : receives
    DEPLOYMENT ||--o{ APPROVAL : requires
    RUNNER_POOL ||--o{ RUNNER : contains
```

建议的关键字段：

```text
projects(id, key, name, owner_group_id, lifecycle, risk_tier)
repositories(id, project_id, git_url, default_branch)
pipeline_runs(id, project_id, commit_sha, definition_ref, status, triggered_by)
artifacts(id, project_id, digest, type, source_run_id, sbom_ref, signature_ref)
environments(id, project_id, name, target_type, namespace_or_target_group, protection_level)
deployments(id, artifact_id, environment_id, desired_revision, status, requested_by)
approvals(id, deployment_id, approver_id, decision, policy_version, decided_at)
```

`digest` 而非可变 tag 是已部署制品的身份；`desired_revision` 是 GitOps 配置提交或 VM 发布清单版本。

## 3. 项目生命周期

创建项目时，平台创建或绑定仓库、项目组、环境、Namespace、服务账号和审计归属。归档项目会停止新部署、冻结配置和按保留策略清理制品；删除必须经过负责人和安全审批，不能只删 Git 仓库。

## 4. 当前推荐

项目是资源授权和成本归属的最小单元。环境属于项目，而不是全局名为“生产”的模糊标签；同名环境以 `project + environment` 唯一。项目负责人负责业务元数据和成员申请，不自动获得生产发布或审计管理权限。

## 5. 失败模式

- 制品没有项目归属：无法实施访问控制和清理。构建完成时校验项目、commit 和流水线运行关联。
- 用镜像 tag 代表版本：tag 可被覆盖。部署记录必须保存 digest。
- 删除项目时直接销毁 Namespace：可能损失取证与恢复能力。先冻结、备份、审批，再按保留策略删除。

## 6. 暂停思考

1. 一个共享基础镜像可否归属多个项目？如何区分发布制品与依赖制品？
2. 项目负责人为何不应天然拥有生产执行权限？
