# 参考资料

以下资料用于核对产品能力和安全基线；具体版本与配置应在实施阶段重新确认。

- [GitLab CI/CD](https://docs.gitlab.com/ci/)
- [GitLab Runner security](https://docs.gitlab.com/runner/security/)
- [Kubernetes security checklist](https://kubernetes.io/docs/concepts/security/security-checklist/)
- [Kubernetes Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Kubernetes Resource Management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Argo CD documentation](https://argo-cd.readthedocs.io/)
- [Flux documentation](https://fluxcd.io/flux/)
- [SLSA specification](https://slsa.dev/spec/)
- [Sigstore documentation](https://docs.sigstore.dev/)
- [SPDX SBOM specification](https://spdx.dev/specifications/)
- [NIST Secure Software Development Framework](https://csrc.nist.gov/Projects/ssdf)
- [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html)

本课程选择 GitOps、SBOM、签名和最小权限等原则，不绑定单一开源产品。实施时应根据公司支持能力、版本生命周期和合规要求选择 GitOps 控制器、镜像扫描器、签名系统与密钥管理产品。
