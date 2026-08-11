# 第 10 章：可观测性、审计与可靠性

## 1. 可追溯交付

每个发布应能从服务版本反查到配置 revision、制品 digest、Pipeline run、源 commit、审批与执行身份；也能从一个高风险审批追查后续部署结果。审计日志只追加，写入独立于项目管理员可修改的数据面。

## 2. 建议指标

```text
pipeline_queue_wait_seconds
pipeline_duration_seconds
runner_utilization_ratio
artifact_verification_failures_total
gitops_reconciliation_lag_seconds
deployment_change_failure_rate
deployment_rollback_total
vm_agent_last_seen_seconds
authorization_denied_total
approval_age_seconds
```

指标标签必须限制基数：项目 ID 可用于聚合，不能把 commit SHA、完整 URL 或用户输入直接作为高基数标签。日志关联使用 request ID、pipeline ID、deployment ID。

## 3. 告警与运行手册

告警应指向可执行动作：

- Runner 队列长期增长：检查资源池、异常任务与排队项目，必要时扩容受影响池。
- GitOps 对账持续失败：暂停继续提升、检查配置和准入拒绝原因，确认现网版本后修复或回退。
- 签名/准入拒绝突增：冻结可疑制品推广，检查签名身份与策略变更。
- VM 代理失联：停止该目标组扩散，依据上次成功版本和代理状态处置。

## 4. 可靠性原则

GitLab、Registry、GitOps、密钥系统和审计存储均需备份、恢复演练和依赖健康监控。管理面短暂不可用不应改变已运行生产工作负载；生产授权、制品验证和部署控制依赖异常时应失败关闭。

## 5. 验证

定期演练：恢复 Registry 元数据和制品、恢复 GitOps 配置仓库、吊销 Runner 凭据、模拟 GitOps 不可用、验证审计记录跨系统关联完整。
