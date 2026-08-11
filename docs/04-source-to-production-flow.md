# 第 4 章：从提交到生产

## 1. Kubernetes 交付流

```mermaid
sequenceDiagram
    actor Dev as 开发者
    participant Git as GitLab
    participant Run as Runner
    participant Reg as Registry
    participant Cfg as 环境配置仓库
    participant Iam as 天枢
    participant Ops as GitOps控制器
    participant K8s as 生产集群
    Dev->>Git: 提交或合并请求
    Git->>Run: 触发测试与构建
    Run->>Reg: 推送digest制品、SBOM、签名
    Dev->>Iam: 申请生产发布
    Iam-->>Cfg: 审批后允许合并配置revision
    Cfg->>Ops: 拉取期望状态
    Ops->>K8s: 对账部署digest
    Ops-->>Git: 写回部署状态与审计链接
```

构建阶段生成 `commit_sha → artifact_digest → SBOM → signature` 证据链。测试、开发环境可由策略自动推进；生产必须使用已批准的配置变更，GitOps 根据 digest 而非 tag 对账。

## 2. VM/物理机交付流

VM 不使用 kubeconfig 或 GitOps 控制器。批准的发布清单指定制品 digest、目标组、部署策略和健康检查；目标侧代理以自己的短期身份拉取制品、校验签名、备份当前版本、幂等执行并回传状态。控制面禁止通过 SSH 交互式复制文件作为常规发布路径。

## 3. 必须保持的不可变性

- 重新构建相同 commit 不自动覆盖已批准制品。
- 环境配置引用 digest、配置 revision 与部署策略版本。
- 部署记录写入请求、审批、应用和验证的时间线。
- 回滚是部署先前已验证的 digest 和配置 revision，不是“再执行一次旧脚本”。

## 4. 失败模式

GitOps 同步失败时不得把 CI 改为直连生产的后门；保留失败状态、告警并按已知健康版本回退。VM 代理断连时停止目标批次扩展，避免控制面不知道实际版本。
