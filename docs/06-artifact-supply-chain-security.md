# 第 6 章：制品供应链安全

## 1. 目标

部署前回答四个问题：制品从哪个 commit 产生、由哪个受信 Runner 构建、依赖是什么、从构建到部署是否被篡改。

## 2. 证据链

```mermaid
flowchart LR
    Commit[受保护commit] --> Build[受控构建]
    Build --> Artifact[制品digest]
    Build --> Sbom[SBOM]
    Build --> Provenance[构建溯源]
    Artifact --> Sign[签名]
    Sbom --> Sign
    Provenance --> Sign
    Sign --> Registry[受控Registry]
    Registry --> Verify[部署前验证]
```

每个发布制品至少关联：源 commit、Pipeline run、构建器身份、digest、SBOM 位置、签名与漏洞扫描结果。部署准入基于 digest 验证签名和策略，不信任“latest”“stable”等可变 tag。

## 3. 当前策略

1. 依赖使用锁文件并从允许的源拉取；对新依赖和许可证进行策略检查。
2. 构建完成产出 SBOM 和溯源声明，再以受控工作负载身份签名。
3. Registry 仅允许 CI 写入、GitOps/VM 代理按读权限拉取；启用不可变仓库规则与保留策略。
4. Kubernetes 准入控制验证签名、允许的 Registry、风险策略和基础镜像规则。
5. 漏洞处置根据严重性、可利用性、暴露面和业务例外决策；不把“有 CVE”简单等同“必须立刻停止所有发布”。

## 4. 失败模式

- 扫描通过后重新推送同名 tag：digest 验证会阻止替换。
- 签名私钥置于 CI 变量：任意 Pipeline 可窃取。改用短期工作负载签名身份。
- 仅扫描应用镜像：基础镜像和构建依赖未受控。SBOM 与策略覆盖全部层级。

## 5. 验收

向测试环境提交未签名镜像、篡改 digest 引用和不允许 Registry 引用，均应被拒绝并生成可检索审计事件。
