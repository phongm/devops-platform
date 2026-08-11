# 第 7 章：环境与 Kubernetes 隔离

## 1. 隔离模型

开发、测试、生产是不同集群；每个集群中，项目拥有独立 Namespace。Namespace 只是命名边界，必须和 RBAC、网络、资源、准入和密钥边界共同使用。

```mermaid
flowchart TB
    subgraph ProdCluster[生产共享集群]
        GitOps[GitOps控制器] --> NsA[project-a Namespace]
        GitOps --> NsB[project-b Namespace]
        NsA --> QuotaA[ResourceQuota]
        NsA --> NetA[NetworkPolicy]
        NsA --> RbacA[项目RBAC]
        NsB --> QuotaB[ResourceQuota]
        NsB --> NetB[NetworkPolicy]
        NsB --> RbacB[项目RBAC]
    end
```

## 2. 基线策略

- 一个项目一个 Namespace；环境标识、成本标签和数据保留标签必填。
- 默认拒绝 Namespace 间入站/出站网络，再显式开放经网关、共享服务或依赖所需路径。
- 使用 ResourceQuota、LimitRange、PriorityClass 与 PodDisruptionBudget 管理资源和可用性。
- 项目服务账号仅能操作自身 Namespace；GitOps 身份按 Namespace 授权，平台管理员权限采用最小集合。
- 准入策略拒绝特权容器、宿主机路径挂载、未签名镜像、缺失资源限制及非允许 Registry。
- Secret 按 Namespace 和工作负载身份发放，禁止跨 Namespace 复制“通用生产密钥”。

## 3. 共享服务

日志、监控、镜像仓库和服务网关可以共享，但其访问策略必须按项目维度过滤。共享数据库或消息系统若缺乏项目级身份、网络和数据隔离，不能因“部署方便”而接入生产。

## 4. 验证与演进

以自动化策略测试验证：Project A 的服务账号不能读 Project B 的 Secret；跨 Namespace 默认连接失败；缺少 limit 的工作负载被拒绝。当工作负载的合规、性能或爆炸半径要求超过共享集群能力时，将其迁至独立集群而不是放松公共策略。
