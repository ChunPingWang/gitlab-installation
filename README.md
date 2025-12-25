# GitLab on Kubernetes (Kind) - 完整教學

這份教學將帶你了解如何在本機電腦上建立一套完整的 GitLab 系統，用於學習 Git 版本控制和團隊協作開發。

---

## 目錄

1. [什麼是 GitLab？](#什麼是-gitlab)
2. [系統架構說明](#系統架構說明)
3. [各元件介紹](#各元件介紹)
4. [安裝前準備](#安裝前準備)
5. [安裝步驟](#安裝步驟)
6. [開始使用 GitLab](#開始使用-gitlab)
7. [GitFlow 工作流程](#gitflow-工作流程)
8. [常見問題](#常見問題)

---

## 什麼是 GitLab？

想像你在寫一份報告，每次修改都想保留之前的版本，以防改錯了可以回復。GitLab 就是幫你做這件事的工具，但它更強大：

- **版本控制**：記錄每一次的修改，隨時可以回到任何一個版本
- **團隊協作**：多人可以同時編輯同一個專案，不會互相覆蓋
- **程式碼審查**：在合併程式碼前，可以讓其他人檢查
- **自動化測試**：每次提交程式碼，自動執行測試確保沒有問題

---

## 系統架構說明

### 整體架構圖

```
你的電腦 (macOS)
│
├── Docker Desktop          ← 容器執行環境（像是一個個獨立的小電腦）
│   │
│   └── Kind Cluster        ← Kubernetes 叢集（管理多個容器的系統）
│       │
│       ├── Control Plane   ← 控制中心（大腦）
│       ├── Worker Node 1   ← 工作節點（手腳）
│       └── Worker Node 2   ← 工作節點（手腳）
│
└── 瀏覽器 → http://gitlab.localhost:8888
```

### GitLab 內部架構

```
                                    使用者
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Ingress Controller                          │
│                   （交通指揮，決定請求送到哪）                      │
└─────────────────────────────────────────────────────────────────┘
                                      │
        ┌─────────────────────────────┼─────────────────────────────┐
        │                             │                             │
        ▼                             ▼                             ▼
┌───────────────┐           ┌───────────────┐           ┌───────────────┐
│   Webservice  │           │   Registry    │           │     MinIO     │
│   (網頁介面)   │           │ (容器映像倉庫) │           │  (檔案儲存)   │
└───────┬───────┘           └───────────────┘           └───────────────┘
        │
        ├──────────────┬──────────────┬──────────────┐
        │              │              │              │
        ▼              ▼              ▼              ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│  PostgreSQL │ │    Redis    │ │   Gitaly    │ │   Sidekiq   │
│  (資料庫)    │ │  (快取)     │ │ (Git 儲存)  │ │ (背景工作)   │
└─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘
```

### 資料流程圖

```
1. 你在瀏覽器輸入網址
   │
   ▼
2. 請求送到 Ingress（port 8888）
   │
   ▼
3. Ingress 看網址決定送到哪個服務
   │
   ├── gitlab.localhost    → Webservice（網頁）
   ├── registry.localhost  → Registry（容器倉庫）
   └── minio.localhost     → MinIO（檔案）
   │
   ▼
4. 服務處理請求，可能需要：
   ├── 查資料庫 → PostgreSQL
   ├── 讀快取   → Redis
   ├── 存取 Git → Gitaly
   └── 背景處理 → Sidekiq
   │
   ▼
5. 回傳結果到你的瀏覽器
```

---

## 各元件介紹

### 基礎設施層

| 元件 | 說明 | 生活比喻 |
|------|------|----------|
| **Docker** | 容器執行環境 | 像是一棟公寓大樓，每個容器是一間獨立的房間 |
| **Kind** | 本機 Kubernetes | 公寓的管理委員會，管理所有房間 |
| **Kubernetes** | 容器編排系統 | 決定哪個服務住哪間房、需要幾間房 |

### GitLab 核心服務

| 元件 | 功能 | 生活比喻 |
|------|------|----------|
| **Webservice** | 網頁介面，你看到的 GitLab 頁面 | 銀行的服務櫃檯 |
| **Sidekiq** | 處理背景工作（寄信、處理 CI/CD） | 後台的行政人員 |
| **Gitaly** | 儲存和管理 Git 倉庫 | 圖書館的書庫 |
| **GitLab Shell** | 處理 SSH 連線（git push/pull） | 圖書館的借還書窗口 |
| **GitLab Runner** | 執行 CI/CD 流水線 | 工廠的生產線 |

### 資料儲存層

| 元件 | 功能 | 生活比喻 |
|------|------|----------|
| **PostgreSQL** | 主要資料庫（使用者、專案、Issue 等） | 戶政事務所的檔案室 |
| **Redis** | 快取和暫存資料 | 便利貼，記錄常用資訊 |
| **MinIO** | 物件儲存（上傳的檔案、CI 產物） | 倉庫，存放各種物品 |
| **Registry** | Docker 映像倉庫 | 貨櫃場，存放打包好的應用程式 |

### 網路層

| 元件 | 功能 | 生活比喻 |
|------|------|----------|
| **Ingress Controller** | 接收外部請求，分發到內部服務 | 大樓的警衛室和指示牌 |

---

## 安裝前準備

### 1. 需要安裝的軟體

```bash
# 檢查 Docker 是否已安裝
docker --version

# 檢查 Kind 是否已安裝
kind version

# 檢查 kubectl 是否已安裝
kubectl version --client

# 檢查 Helm 是否已安裝（如果沒有，執行下一步）
helm version
```

### 2. 安裝 Helm（如果還沒安裝）

```bash
brew install helm
```

### 3. 設定 hosts 檔案

讓你的電腦知道 `gitlab.localhost` 要連到本機：

```bash
sudo sh -c 'echo "127.0.0.1 gitlab.localhost registry.localhost minio.localhost" >> /etc/hosts'
```

---

## 安裝步驟

### 步驟 1：建立 Kind Cluster

Kind 配置檔 `kind-gitlab-config.yaml`：

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: gitlab
nodes:
  - role: control-plane
    kubeadmConfigPatches:
      - |
        kind: InitConfiguration
        nodeRegistration:
          kubeletExtraArgs:
            node-labels: "ingress-ready=true"
    extraPortMappings:
      # HTTP - 網頁存取
      - containerPort: 80
        hostPort: 8888
        protocol: TCP
      # HTTPS - 安全連線
      - containerPort: 443
        hostPort: 9443
        protocol: TCP
      # SSH - Git 操作
      - containerPort: 32022
        hostPort: 2222
        protocol: TCP
  - role: worker
  - role: worker
```

執行建立：

```bash
kind create cluster --config kind-gitlab-config.yaml
```

### 步驟 2：安裝 Ingress Controller

```bash
# 安裝 NGINX Ingress Controller
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml

# 等待 Ingress Controller 準備就緒
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=180s
```

### 步驟 3：安裝 GitLab

```bash
# 加入 GitLab Helm 倉庫
helm repo add gitlab https://charts.gitlab.io/
helm repo update

# 建立 namespace
kubectl create namespace gitlab

# 安裝 GitLab
helm install gitlab gitlab/gitlab \
  --namespace gitlab \
  --values gitlab-values.yaml \
  --timeout 15m
```

### 步驟 4：等待所有服務啟動

```bash
# 查看 Pod 狀態（等待全部變成 Running）
kubectl get pods -n gitlab -w

# 大約需要 5-10 分鐘，取決於電腦效能
```

### 步驟 5：取得登入密碼

```bash
kubectl get secret gitlab-gitlab-initial-root-password \
  -n gitlab \
  -o jsonpath='{.data.password}' | base64 -d && echo
```

---

## 開始使用 GitLab

### 登入 GitLab

1. 開啟瀏覽器，前往 http://gitlab.localhost:8888
2. 使用以下帳號登入：
   - **帳號**：`root`
   - **密碼**：（上一步取得的密碼）

### 設定 SSH 金鑰（用於 git push）

1. 產生 SSH 金鑰（如果還沒有）：
   ```bash
   ssh-keygen -t ed25519 -C "your_email@example.com"
   ```

2. 複製公鑰：
   ```bash
   cat ~/.ssh/id_ed25519.pub
   ```

3. 在 GitLab 網頁上：
   - 點右上角頭像 → Preferences
   - 左側選單選 SSH Keys
   - 貼上公鑰並儲存

4. 設定 SSH config（`~/.ssh/config`）：
   ```
   Host gitlab.localhost
       HostName 127.0.0.1
       Port 2222
       User git
       IdentityFile ~/.ssh/id_ed25519
   ```

5. 測試連線：
   ```bash
   ssh -T git@gitlab.localhost
   ```

### 建立第一個專案

1. 登入後點選 "New project"
2. 選擇 "Create blank project"
3. 輸入專案名稱，例如 `my-first-project`
4. 點選 "Create project"

### Clone 專案到本機

```bash
git clone git@gitlab.localhost:root/my-first-project.git
cd my-first-project
```

---

## GitFlow 工作流程

GitFlow 是一種分支管理策略，幫助團隊有組織地開發軟體。

### 分支說明

```
main (主分支)
│
├── develop (開發分支)
│   │
│   ├── feature/login     ← 開發新功能
│   ├── feature/payment   ← 開發新功能
│   │
│   └── release/1.0       ← 準備發布
│
└── hotfix/bug-fix        ← 緊急修復
```

| 分支類型 | 用途 | 生命週期 |
|----------|------|----------|
| `main` | 正式版本，永遠保持可部署狀態 | 永久 |
| `develop` | 開發中的版本，整合所有功能 | 永久 |
| `feature/*` | 開發單一新功能 | 功能完成後刪除 |
| `release/*` | 準備發布，修正小問題 | 發布後刪除 |
| `hotfix/*` | 緊急修復正式版的 bug | 修復後刪除 |

### 實際操作範例

#### 1. 初始化專案

```bash
# 建立 develop 分支
git checkout -b develop
git push -u origin develop
```

#### 2. 開發新功能

```bash
# 從 develop 建立功能分支
git checkout develop
git checkout -b feature/user-login

# 開發功能...
echo "// Login feature" > login.js
git add .
git commit -m "Add user login feature"

# 推送到 GitLab
git push -u origin feature/user-login
```

#### 3. 在 GitLab 上建立 Merge Request

1. 前往 GitLab 網頁
2. 你會看到提示 "Create merge request"
3. 點選後填寫說明
4. 指定審查者（Reviewer）
5. 等待審查通過後合併

#### 4. 審查與合併

```bash
# 審查者可以在網頁上留言
# 或 checkout 分支來測試
git fetch origin
git checkout feature/user-login

# 測試沒問題後，在網頁上點 "Merge"
```

#### 5. 準備發布

```bash
# 從 develop 建立 release 分支
git checkout develop
git checkout -b release/1.0

# 更新版本號、修正小問題
echo "1.0.0" > VERSION
git add .
git commit -m "Bump version to 1.0.0"

# 合併到 main 和 develop
git checkout main
git merge release/1.0
git tag v1.0.0

git checkout develop
git merge release/1.0

# 刪除 release 分支
git branch -d release/1.0
```

### GitFlow 流程圖

```
時間軸 →

main:     ●─────────────────────────●──────────● (v1.0)
           \                       /          /
develop:    ●───●───●───●───●───●─────●───●──●
                 \     /         \   /
feature:          ●───●           ●─●
                (login)        (payment)
```

---

## 常見問題

### Q1: 無法連線到 GitLab？

```bash
# 1. 確認 cluster 正在運行
kubectl get nodes --context kind-gitlab

# 2. 確認所有 Pod 都在運行
kubectl get pods -n gitlab --context kind-gitlab

# 3. 重啟 Ingress Controller
kubectl rollout restart deployment/ingress-nginx-controller -n ingress-nginx

# 4. 確認 hosts 設定
cat /etc/hosts | grep gitlab
```

### Q2: 忘記 root 密碼？

```bash
kubectl get secret gitlab-gitlab-initial-root-password \
  -n gitlab -o jsonpath='{.data.password}' | base64 -d && echo
```

### Q3: SSH 連線失敗？

```bash
# 測試 SSH 連線（加 -v 看詳細資訊）
ssh -Tv git@gitlab.localhost

# 確認 SSH config 設定正確
cat ~/.ssh/config
```

### Q4: 如何查看 GitLab 日誌？

```bash
# 查看特定 Pod 的日誌
kubectl logs -n gitlab deployment/gitlab-webservice-default

# 即時追蹤日誌
kubectl logs -n gitlab deployment/gitlab-webservice-default -f
```

### Q5: 如何刪除整個環境？

```bash
# 刪除 Kind cluster（這會刪除所有資料）
kind delete cluster --name gitlab
```

---

## 連接埠對照表

| 服務 | 內部 Port | 外部 Port | 用途 |
|------|-----------|-----------|------|
| HTTP | 80 | 8888 | 網頁存取 |
| HTTPS | 443 | 9443 | 安全連線 |
| SSH | 32022 | 2222 | Git SSH |

---

## 學習資源

- [Git 官方教學](https://git-scm.com/book/zh-tw/v2)
- [GitLab 官方文件](https://docs.gitlab.com/)
- [GitFlow 原始文章](https://nvie.com/posts/a-successful-git-branching-model/)
- [Kubernetes 基礎教學](https://kubernetes.io/docs/tutorials/)

---

## 技術規格

- **GitLab 版本**：透過 Helm Chart 安裝的最新穩定版
- **Kubernetes**：v1.34.0 (Kind)
- **需求資源**：建議至少 8GB RAM、4 CPU cores

---

*最後更新：2025-12-25*
