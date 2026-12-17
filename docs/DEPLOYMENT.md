# Python Ops Service 部署与运维手册

本文记录项目从本地构建、Kubernetes 部署、前端监控控制台访问到服务器验收的完整流程。文档不包含任何密码、私钥、Token 或其他真实凭据。

## 1. 部署架构

```text
浏览器
  │
  ├─ HTTP 80（服务器 Nginx）
  │       └─ 反向代理到前端 NodePort 30100
  │              ├─ 静态监控页面
  │              └─ /api/* → python-ops-service
  │
  └─ Kubernetes Namespace: ops-demo
          ├─ python-ops-service      后端 API
          ├─ python-ops-console      React/Vite 前端
          ├─ prometheus              指标采集
          ├─ alertmanager            活动告警
          └─ grafana                 指标可视化
```

当前公网演示地址为：

```text
http://47.108.204.14/
```

服务器目前提供 HTTP 80。安全组放行 443 不代表服务器已经配置 HTTPS；如果访问 `https://47.108.204.14/`，需要先配置域名、证书和 Nginx 443 监听。

## 2. 本地准备

要求：

- Docker Desktop 已启动
- `kubectl` 可用，并且上下文指向目标集群
- Node.js 20+、npm 10+
- Git

检查：

```powershell
docker version
kubectl version --client
kubectl config current-context
node --version
npm --version
```

## 3. 本地测试与构建

### 3.1 后端

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
pytest -q
```

后端重点检查：

```text
GET /healthz
GET /api/overview
GET /api/metrics?range=30m&step=60s
GET /api/alerts
GET /api/release
```

### 3.2 前端

```powershell
Set-Location frontend
npm ci
npm run lint
npm run build
npm test -- --run
Set-Location ..
```

前端生产文件应生成在 `frontend/dist/`，不得包含密码、Token、私钥、Kubernetes 配置或内部节点地址。

## 4. Docker 镜像构建

后端镜像：

```powershell
docker build -t python-ops-service:local .
```

前端镜像：

```powershell
docker build -t python-ops-console:local frontend
```

本地启动前端容器后检查：

```powershell
docker run --rm -p 8080:8080 python-ops-console:local
```

浏览器访问 `http://127.0.0.1:8080/`，并检查 `/api/overview`。前端 Nginx 的 `/api/` 应代理到后端服务，不能把 Prometheus 或 Alertmanager 地址直接暴露给浏览器。

## 5. Kubernetes 部署

### 5.1 渲染清单

```powershell
kubectl kustomize deploy/overlays/cloud > deploy-rendered.yaml
```

检查清单中是否存在：

- `python-ops-service` Deployment 和 Service
- `python-ops-console` Deployment 和 Service
- 前端 NodePort `30100`
- 后端 NodePort `30080`
- Prometheus `30090`
- Grafana `30300`
- 非 root、只读根文件系统、资源限制和健康探针

### 5.2 部署

```powershell
kubectl apply -k deploy/overlays/cloud
kubectl -n ops-demo rollout status deployment/python-ops-service --timeout=180s
kubectl -n ops-demo rollout status deployment/python-ops-console --timeout=180s
```

### 5.3 部署后检查

```powershell
kubectl -n ops-demo get pods -o wide
kubectl -n ops-demo get svc
kubectl -n ops-demo get deploy
kubectl -n ops-demo get events --sort-by=.lastTimestamp
```

所有应用 Pod 应为 `Running` 且 `READY` 为期望副本数。发现 `ImagePullBackOff` 时，先检查镜像仓库、镜像标签和节点网络；不要把无关 Namespace 中的示例 Pod 状态当作本项目故障。

## 6. 服务器 SSH 检查

在 Windows 本机执行时，私钥只作为 SSH 的 `-i` 参数传入，不要打印、复制、提交或写入日志：

```powershell
$key = 'D:\ICT\_k8s.pem'
ssh -i $key root@47.108.204.14
```

如果实际私钥路径不同，只替换 `$key` 的路径。不要使用 `Get-Content`、`type`、`cat` 等命令查看私钥内容。

## 7. 服务器验收命令

### 7.1 集群与工作负载

```bash
kubectl get nodes
kubectl -n ops-demo get pods,svc,deploy
kubectl -n ops-demo rollout status deploy/python-ops-service
kubectl -n ops-demo rollout status deploy/python-ops-console
```

### 7.2 应用接口

```bash
curl -fsS http://127.0.0.1:30080/healthz
curl -fsS http://127.0.0.1:30080/api/overview
curl -fsS http://127.0.0.1:30080/api/metrics?range=30m\&step=60s
curl -fsS http://127.0.0.1:30080/api/alerts
curl -fsS http://127.0.0.1:30080/api/release
curl -fsS http://127.0.0.1:30100/
curl -fsS http://127.0.0.1:30100/api/overview
```

### 7.3 Prometheus、Alertmanager 和资源指标

```bash
curl -fsS http://127.0.0.1:30090/-/ready
curl -fsS http://127.0.0.1:30300/api/health
kubectl top nodes
kubectl -n ops-demo top pods
kubectl -n ops-demo get --raw '/apis/metrics.k8s.io/v1beta1/nodes'
```

如果 `kubectl top` 不可用，检查：

```bash
kubectl -n kube-system get deploy metrics-server
kubectl -n kube-system logs deploy/metrics-server --tail=100
kubectl get apiservice v1beta1.metrics.k8s.io
```

### 7.4 Nginx 与公网入口

```bash
sudo nginx -t
sudo systemctl is-active nginx
sudo ss -lntp | grep -E ':(80|443)\b'
curl -I http://127.0.0.1/
curl -fsS http://127.0.0.1/api/overview
sudo tail -n 50 /var/log/nginx/access.log
sudo tail -n 50 /var/log/nginx/error.log
```

当前 HTTP 代理的核心配置应等价于：

```nginx
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://127.0.0.1:30100;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

如果服务器本机访问成功、外部访问失败，按以下顺序检查：

1. 云安全组是否放行 TCP 80。
2. `ss -lntp` 是否显示 `0.0.0.0:80`。
3. Nginx access log 是否出现外部请求。
4. 云主机公网 IP 是否仍为 `47.108.204.14`。
5. 本机代理、VPN、浏览器缓存或 HTTPS 自动升级是否影响访问。

## 8. HTTPS 配置清单

正式 HTTPS 需要：

1. 一个解析到 `47.108.204.14` 的域名。
2. 安全组放行 TCP 80 和 TCP 443。
3. 使用域名申请可信 TLS 证书。
4. Nginx 配置 `listen 443 ssl`、证书和私钥。
5. 将 HTTP 80 重定向到 HTTPS 443。
6. 配置证书续期和 Nginx reload。
7. 验证 `/`、`/api/overview`、`/api/metrics`、`/api/alerts` 和 `/api/release`。

没有域名时不要把 `https://47.108.204.14/` 当作已配置好的入口。自签名证书只能用于内部测试，浏览器会显示证书警告。

## 9. 回滚

先查看历史版本：

```bash
kubectl -n ops-demo rollout history deploy/python-ops-service
kubectl -n ops-demo rollout history deploy/python-ops-console
```

回滚：

```bash
kubectl -n ops-demo rollout undo deploy/python-ops-service
kubectl -n ops-demo rollout undo deploy/python-ops-console
kubectl -n ops-demo rollout status deploy/python-ops-service --timeout=180s
kubectl -n ops-demo rollout status deploy/python-ops-console --timeout=180s
```

回滚后重新执行第 7 节验收命令。

## 10. 当前检查结论

最近一次服务器检查结果：

- 后端 Deployment：运行正常，2 个副本就绪。
- 前端监控控制台：运行正常，1 个副本就绪。
- `/healthz`、`/api/overview`、`/api/metrics`、`/api/alerts`、`/api/release`：已验证返回成功。
- Prometheus、Alertmanager、Grafana：已启动。
- `kubectl top`：metrics-server 正常时可用。
- 前端 NodePort：`30100`。
- 后端 NodePort：`30080`。
- 当前公网入口：HTTP 80；HTTPS 443 仅在安全组层面放行，尚未配置 TLS 服务。

部署新版本后，必须再次执行第 7 节的接口、Pod、Nginx 和资源指标检查，确认前后端使用同一版本并且没有新增告警。
