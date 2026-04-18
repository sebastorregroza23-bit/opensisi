---
summary: "使用Kustomize将OpenClaw网关部署到Kubernetes集群"
read_when:
  - 你想在Kubernetes集群上运行OpenClaw
  - 你想在Kubernetes环境中测试OpenClaw
title: "Kubernetes"
---

# Kubernetes上的OpenClaw

在Kubernetes上运行OpenClaw的最小起点——不是生产就绪部署。它涵盖了核心资源，旨在适应你的环境。

## 为什么不使用Helm？

OpenClaw是一个带一些配置文件的单容器。有趣的自定义在代理内容（markdown文件、技能、配置覆盖）中，而不是基础设施模板化。Kustomize在没有Helm图表开销的情况下处理覆盖。如果你的部署变得更复杂，Helm图表可以分层在这些清单之上。

## 你需要什么

- 一个运行中的Kubernetes集群（AKS、EKS、GKE、k3s、kind、OpenShift等）
- 连接到你的集群的`kubectl`
- 至少一个模型提供商的API密钥

## 快速开始

```bash
# 替换为你的提供商：ANTHROPIC、GEMINI、OPENAI或OPENROUTER
export <PROVIDER>_API_KEY="..."
./scripts/k8s/deploy.sh

kubectl port-forward svc/openclaw 18789:18789 -n openclaw
open http://localhost:18789
```

检索控制UI配置的共享密钥。此部署脚本默认创建令牌认证：

```bash
kubectl get secret openclaw-secrets -n openclaw -o jsonpath='{.data.OPENCLAW_GATEWAY_TOKEN}' | base64 -d
```

对于本地调试，`./scripts/k8s/deploy.sh --show-token`在部署后打印令牌。

## 使用Kind进行本地测试

如果你没有集群，使用[Kind](https://kind.sigs.k8s.io/)在本地创建一个：

```bash
./scripts/k8s/create-kind.sh           # 自动检测docker或podman
./scripts/k8s/create-kind.sh --delete  # 拆除
```

然后像往常一样使用`./scripts/k8s/deploy.sh`部署。

## 逐步

### 1) 部署

**选项A** — 环境中的API密钥（一步）：

```bash
# 替换为你的提供商：ANTHROPIC、GEMINI、OPENAI或OPENROUTER
export <PROVIDER>_API_KEY="..."
./scripts/k8s/deploy.sh
```

该脚本创建一个带有API密钥和自动生成的网关令牌的Kubernetes Secret，然后部署。如果Secret已经存在，它会保留当前的网关令牌和任何未更改的提供商密钥。

**选项B** — 单独创建密钥：

```bash
export <PROVIDER>_API_KEY="..."
./scripts/k8s/deploy.sh --create-secret
./scripts/k8s/deploy.sh
```

如果你想要将令牌打印到stdout进行本地测试，请在任一命令中使用`--show-token`。

### 2) 访问网关

```bash
kubectl port-forward svc/openclaw 18789:18789 -n openclaw
open http://localhost:18789
```

## 部署了什么

```
命名空间：openclaw（可通过OPENCLAW_NAMESPACE配置）
├── Deployment/openclaw        # 单个pod，初始化容器 + 网关
├── Service/openclaw           # 端口18789上的ClusterIP
├── PersistentVolumeClaim      # 10Gi用于代理状态和配置
├── ConfigMap/openclaw-config  # openclaw.json + AGENTS.md
└── Secret/openclaw-secrets    # 网关令牌 + API密钥
```

## 自定义

### 代理指令

编辑`scripts/k8s/manifests/configmap.yaml`中的`AGENTS.md`并重新部署：

```bash
./scripts/k8s/deploy.sh
```

### 网关配置

编辑`scripts/k8s/manifests/configmap.yaml`中的`openclaw.json`。有关完整参考，请参见[网关配置](/gateway/configuration)。

### 添加提供商

使用导出的额外密钥重新运行：

```bash
export ANTHROPIC_API_KEY="..."
export OPENAI_API_KEY="..."
./scripts/k8s/deploy.sh --create-secret
./scripts/k8s/deploy.sh
```

现有的提供商密钥保留在Secret中，除非你覆盖它们。

或者直接修补Secret：

```bash
kubectl patch secret openclaw-secrets -n openclaw \
  -p '{"stringData":{"<PROVIDER>_API_KEY":"..."}}'
kubectl rollout restart deployment/openclaw -n openclaw
```

### 自定义命名空间

```bash
OPENCLAW_NAMESPACE=my-namespace ./scripts/k8s/deploy.sh
```

### 自定义镜像

编辑`scripts/k8s/manifests/deployment.yaml`中的`image`字段：

```yaml
image: ghcr.io/openclaw/openclaw:latest # 或固定到来自https://github.com/openclaw/openclaw/releases的特定版本
```

### 超出端口转发暴露

默认清单将网关绑定到pod内部的回环。这适用于`kubectl port-forward`，但不适用于需要到达pod IP的Kubernetes`Service`或Ingress路径。

如果你想通过Ingress或负载均衡器暴露网关：

- 将`scripts/k8s/manifests/configmap.yaml`中的网关绑定从`loopback`更改为与你的部署模型匹配的非回环绑定
- 保持网关认证启用，并使用适当的TLS终止入口点
- 使用支持的Web安全模型为远程访问配置控制UI（例如HTTPS/Tailscale Serve和需要时的显式允许源）

## 重新部署

```bash
./scripts/k8s/deploy.sh
```

这会应用所有清单并重启pod以获取任何配置或密钥更改。

## 拆除

```bash
./scripts/k8s/deploy.sh --delete
```

这会删除命名空间和其中的所有资源，包括PVC。

## 架构说明

- 网关默认绑定到pod内部的回环，因此包含的设置是为`kubectl port-forward`
- 没有集群范围的资源——所有内容都在单个命名空间中
- 安全性：`readOnlyRootFilesystem`，`drop: ALL`能力，非root用户（UID 1000）
- 默认配置将控制UI保持在更安全的本地访问路径上：回环绑定加上`kubectl port-forward`到`http://127.0.0.1:18789`
- 如果你超出localhost访问，使用支持的远程模型：HTTPS/Tailscale加上适当的网关绑定和控制UI源设置
- 密钥在临时目录中生成并直接应用于集群——没有密钥材料写入repo检出

## 文件结构

```
scripts/k8s/
├── deploy.sh                   # 创建命名空间 + 密钥，通过kustomize部署
├── create-kind.sh              # 本地Kind集群（自动检测docker/podman）
└── manifests/
    ├── kustomization.yaml      # Kustomize基础
    ├── configmap.yaml          # openclaw.json + AGENTS.md
    ├── deployment.yaml         # 带有安全加固的Pod规格
    ├── pvc.yaml                # 10Gi持久存储
    └── service.yaml            # 18789上的ClusterIP
```
