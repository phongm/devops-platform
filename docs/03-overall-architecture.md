# 第 3 章：总体架构

## 1. 控制面与执行面

控制面管理项目、权限、流水线定义、环境期望状态、审批和审计；执行面运行 Runner、GitOps 控制器、Kubernetes 工作负载及 VM 部署代理。两者分离可避免构建凭据成为生产控制凭据。

```mermaid
flowchart TB
    subgraph ControlPlane[控制面]
        GitLab[GitLab]
        Auth[天枢IAM]
        Registry[Registry]
        Config[环境配置仓库]
        Audit[审计与观测]
    end
    subgraph BuildPlane[构建执行面]
        Runner[Runner池]
    end
    subgraph DeliveryPlane[交付执行面]
        GitOps[GitOps控制器]
        VmAgent[VM部署代理]
    end
    GitLab --> Runner
    Runner --> Registry
    Runner --> Config
    Config --> GitOps
    Auth --> GitLab
    Auth --> GitOps
    GitOps --> Audit
    VmAgent --> Audit
```

## 2. 组件职责

- GitLab：源代码、合并请求、Pipeline 调度、受保护分支与配置审查。
- Runner：在受限运行时执行测试与构建；只获取任务所需的短期凭据。
- Registry：保存带 digest 的制品、SBOM、签名与保留策略。
- 环境配置仓库：声明环境期望状态，生产变更必须可评审、可回退。
- GitOps 控制器：从生产集群内拉取并对账期望状态，是 Kubernetes 的唯一常规写入者。
- VM 部署代理：从受控发布清单拉取经过验证的制品，在目标组执行幂等部署。

## 3. 网络与凭据边界

Runner 可以访问 GitLab、依赖代理、Registry 和非生产测试依赖；不能访问生产 Kubernetes API。GitOps 使用集群内最小 RBAC；生产集群不接受来自 CI 的 kubeconfig。密钥由受控 Secret 系统按环境和工作负载身份发放，不进入仓库、日志或镜像层。

## 4. 演进触发器

当共享 Runner 出现资源争抢、特定项目存在不可信构建或合规隔离要求时，引入专用 Runner 池。当单一 GitOps 控制器或配置仓库成为变更瓶颈时，按集群或业务域拆分，但保持统一审计模型。
