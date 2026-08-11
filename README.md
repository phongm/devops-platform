# 行云：企业 DevOps 研发中台设计课程

> 为单家公司约 100 个项目建立一条可审计、可复现、可回滚的交付链路：提交代码 → 自动测试 → 构建不可变制品 → 受控部署。

## 1. 这门课解决什么问题

手工 `npm build`、上传服务器并重启的问题不只是效率低：产物不可追溯、环境差异不可证明、生产权限难以约束，故障也无法可靠回滚。行云把研发交付统一为项目、流水线、制品、环境和部署记录，并把生产变更收敛到 GitOps。

## 2. 已确认设计基线

- 服务一家企业，约 100 个项目；不是面向外部公司的 SaaS。
- 代码托管与 CI 使用自建 GitLab；运行基础设施使用自建 Kubernetes。
- 工作负载同时包含 Kubernetes 应用与传统 VM/物理机应用。
- 开发、测试、生产各使用一个共享 Kubernetes 集群；项目通过 Namespace 隔离。
- 生产部署先经过审批，再由 GitOps 控制器拉取已批准的环境配置执行；CI Runner 没有生产集群写权限。
- [天枢权限中心](../auth-center/README.md) 是生产投入前的强前置依赖，负责 OIDC、项目范围 RBAC、授权决策和审计。行云不重复建设 IAM。

以下参数尚未确认，因此不会伪造容量数字：并发 Pipeline 数、构建时长、镜像保留量、发布频率、SLO、RPO/RTO、合规要求和预算。第 0 章说明如何获取这些数据。

## 3. 当前推荐

**GitLab + 分级隔离 Runner + 制品仓库 + 环境配置仓库 + GitOps 控制器 + VM 部署代理**。

核心原则：

1. 同一个 Git commit 只构建一次；测试通过后提升同一不可变制品，而不是在每个环境重新构建。
2. CI 负责验证、构建和提出环境变更；生产集群仅信任 GitOps 控制器与已验证制品。
3. 项目、环境、Runner、服务账号和审计事件均具备明确归属；默认拒绝跨项目与跨环境访问。
4. Kubernetes 与 VM 使用同一发布记录、审批与制品追溯模型，但部署执行器不同。

```mermaid
flowchart LR
    Developer[开发者] --> GitLab[自建GitLab]
    GitLab --> Pipeline[Pipeline编排]
    Pipeline --> RunnerPool[隔离Runner池]
    RunnerPool --> Test[测试质量门禁]
    RunnerPool --> Build[构建扫描签名]
    Build --> Registry[制品与镜像仓库]
    Build --> ConfigRepo[环境配置仓库]
    ConfigRepo --> GitOps[GitOps控制器]
    GitOps --> DevCluster[开发集群]
    GitOps --> TestCluster[测试集群]
    GitOps --> ProdCluster[生产集群]
    Pipeline --> VmAgent[VM部署代理]
    VmAgent --> VmTargets[VM或物理机]
    AuthCenter[天枢权限中心] --> GitLab
    AuthCenter --> Pipeline
    AuthCenter --> GitOps
```

## 4. 学习路线

1. [需求、边界与容量](docs/00-requirements-and-capacity.md)
2. [项目领域模型与治理](docs/01-domain-model-and-project-governance.md)
3. [身份、授权与生产审批](docs/02-identity-authorization-and-approval.md)
4. [总体架构](docs/03-overall-architecture.md)
5. [从提交到生产](docs/04-source-to-production-flow.md)
6. [Runner 与构建隔离](docs/05-runner-and-build-isolation.md)
7. [制品供应链安全](docs/06-artifact-supply-chain-security.md)
8. [环境与 Kubernetes 隔离](docs/07-environment-and-kubernetes-isolation.md)
9. [GitOps 与 VM 交付](docs/08-gitops-and-vm-delivery.md)
10. [质量门禁、发布与回滚](docs/09-quality-gates-release-and-rollback.md)
11. [可观测性、审计与可靠性](docs/10-observability-audit-and-reliability.md)
12. [扩容、恢复与演进](docs/11-scaling-disaster-recovery-and-evolution.md)

最后完成[练习答案](docs/12-exercise-answers.md)并查阅[参考资料](docs/13-references.md)。

## 5. 验收目标

读者应能证明：未授权用户无法发布生产；Runner 无法直接写生产集群；被篡改或未签名的制品不能部署；环境配置回退能恢复服务；一个项目的资源与网络策略不能影响另一个项目；VM 和 Kubernetes 的发布均可从部署记录追溯至 commit、制品、审批和执行结果。
