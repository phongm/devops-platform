# 第 8 章：GitOps 与 VM 交付

## 1. 为什么生产选择 GitOps

CI 将经过测试的 digest 提议到环境配置仓库，审批通过后才允许合并。生产集群内的 GitOps 控制器拉取配置并持续对账，因此生产访问权不被分发给 100 个项目的 CI 任务。

```mermaid
sequenceDiagram
    participant CI as CI Runner
    participant Repo as 环境配置仓库
    participant Appr as 审批策略
    participant Go as GitOps控制器
    participant Api as 生产Kubernetes API
    CI->>Repo: 创建引用digest的变更
    Appr-->>Repo: 批准后合并
    Go->>Repo: 拉取revision
    Go->>Api: 以最小RBAC对账
    Go-->>Repo: 写回健康状态
```

配置仓库按环境目录或仓库隔离，生产分支受保护；控制器只订阅被授权路径。漂移由控制器检测和修复，人工 `kubectl` 修改应被记录并按流程回归到 Git。

## 2. VM/物理机策略

VM 交付不应退化为 Runner SSH。使用目标侧代理或受控编排器：

1. 控制面发布经审批的清单：digest、目标组、策略、健康检查、回滚版本。
2. 代理拉取清单和制品，校验签名与目标授权。
3. 代理在分批目标上执行幂等安装/切换，检查健康后再推进。
4. 失败停止扩散，恢复已保存的版本并上报部署记录。

目标分组、代理身份和密钥均按项目与环境隔离；生产代理不接受来自任意 Pipeline 的远程命令。

## 3. 一致的发布契约

不论 K8s 还是 VM，发布记录都保存 `project、environment、artifact_digest、config_revision、request、approval、executor、health_result`。差异只在执行器：K8s 是拉取式控制器，VM 是目标侧代理。

## 4. 故障处理

GitOps 失去仓库连接时保留当前健康状态并告警，不能自动切换到 CI 直连。VM 代理无法验证签名或无法获取清单时必须失败关闭；网络恢复后从清单重新收敛，而非重复执行不透明脚本。
