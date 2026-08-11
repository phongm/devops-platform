# 第 2 章：身份、授权与生产审批

## 1. 前置依赖

生产使用行云前，天枢必须已提供 OIDC 登录、服务账号身份、项目范围角色授权、授权决策 API 与不可修改的审计事件。若这些能力未实现，平台可以完成文档和非生产演练，但不能声称满足企业生产控制要求。

## 2. 授权模型

行云作为 PEP，将动作和资源交给天枢 PDP 决策：

```text
subject: user 或 workload identity
action: pipeline.run | artifact.promote | deployment.request | deployment.approve | deployment.execute
resource: project:<id> | environment:<project>/<name> | runner-pool:<id>
context: commit, changeWindow, mfaLevel, requestId, riskTier
```

建议角色为项目查看者、开发者、维护者、发布申请者、生产审批者、平台运维者、安全审计者。授权必须带项目或环境范围；平台运维者不自动成为项目生产审批者。

## 3. 职责分离

生产策略至少要求：

```text
部署申请人 != 审批人
提交该变更的开发者 != 唯一生产审批人
修改审批策略的人 != 审计该策略的人
CI Runner != 生产集群执行身份
```

高风险项目可增加近期 MFA、指定变更窗口、双人审批和紧急发布事后复核。紧急发布不绕过审计，只允许受控 Break Glass 身份短时执行。

## 4. 审批状态机

```mermaid
stateDiagram-v2
    [*] --> Requested
    Requested --> Rejected
    Requested --> Approved
    Approved --> Applied: GitOps同步或VM代理执行
    Approved --> Expired
    Applied --> Verified
    Applied --> Failed
    Verified --> RolledBack
    Failed --> RolledBack
```

审批绑定不可变输入：制品 digest、目标环境、配置变更 revision、风险等级和策略版本。任一输入改变，都必须重新审批。

## 5. 失败模式与验证

- 仅在 GitLab UI “保护分支”：无法覆盖 API、GitOps 与 VM 路径。每个执行点均调用授权决策并记录结果。
- 审批只关联镜像 tag：被重新标记后审批失效。验证摘要变化会使审批自动失效。
- 共享长效 Token：无法归因或撤销。使用工作负载身份和短期凭据，并测试撤权传播。
