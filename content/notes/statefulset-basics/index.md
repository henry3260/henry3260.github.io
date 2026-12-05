---
title: "StatefulSet（一）基礎"
date: 2026-12-06T03:00:00+08:00
tags: ["Kubernetes", "StatefulSet"]
description: "StatefulSet 是 Kubernetes 內建、用來跑「需要固定身分和持久儲存」的長時間服務的資源。這篇整理它提供的三個保證、和 Deployment 的差別，以及使用時要注意的地方。"
TocOpen: true
---

**StatefulSet 是 Kubernetes 內建、用來跑「需要固定身分和持久儲存」的長時間服務的資源**，典型例子是資料庫、Kafka、ZooKeeper、etcd。

它和 Deployment、DaemonSet、Job 一樣屬於內建的工作負載資源（`apiVersion: apps/v1`），由 kube-controller-manager 裡的 StatefulSet controller 管理，**不是 CRD**。對比一下：Kueue 的 `ClusterQueue`、`Workload`，或是 LeaderWorkerSet，才是需要另外安裝的 CRD。

## 為什麼需要 StatefulSet

Deployment 的 Pod 是「可互換的」：名字是隨機的，被重建後就是一個新的身分，通常也不帶自己的資料。這對無狀態的 Web / API 服務剛好。

但資料庫這類服務不一樣：每個副本有自己的資料和角色（例如 primary / replica），彼此不能互換。Pod 重建之後，必須還是「同一個人」、拿回「同一份資料」。StatefulSet 就是為了這個需求設計的。

## StatefulSet 提供的三個保證

![StatefulSet 的穩定狀態：每個 Pod 固定綁定自己的名稱、DNS 與 PVC](stable-state-zh.svg)

*圖中的 `web-0.nginx` 是簡寫，完整 DNS 是 `web-0.nginx.default.svc.cluster.local`。圖示來自 [Kubernetes Icons Set](https://github.com/kubernetes/community/tree/master/icons)（CC BY 4.0）。*

### 穩定的網路識別

Pod 名稱固定是 `web-0`、`web-1`、`web-2`，依序編號，不是隨機字串。搭配 headless Service，每個 Pod 都有自己固定的 DNS，例如 `web-0.nginx.default.svc.cluster.local`（格式是 `<Pod 名稱>.<Service 名稱>.<namespace>.svc.cluster.local`）。

### 穩定的持久儲存

用 `volumeClaimTemplates` 幫每個 Pod 建自己的 PVC（`data-web-0`…）。Pod 被重建後會接回同一個 PVC。

> **什麼是 PVC？**
>
> PVC（PersistentVolumeClaim，持久卷宣告）是 Pod 向叢集「申請儲存空間」的單子，例如「我要 10Gi、可讀寫」。
>
> 真正的儲存空間叫 **PV**（PersistentVolume），可能是雲端硬碟、NFS 或節點上的磁碟。PVC 送出後，Kubernetes 會把它綁定到一個符合條件的 PV；有設定 StorageClass 的話，會自動建立新的 PV。
>
> 可以把 PVC 想成「借據」、PV 想成「實際借到的那顆硬碟」：Pod 只要拿著借據，不用管硬碟實際在哪裡。
>
> PVC 的生命週期跟 Pod 是分開的。Pod 刪掉重建，PVC 跟裡面的資料都還在，所以新的 Pod 可以接回原本的資料。
>
> StatefulSet 建的 PVC 名稱是「模板名稱-Pod 名稱」。例如模板叫 `data`、StatefulSet 叫 `web`，就會產生 `data-web-0`、`data-web-1`…

### 有順序的部署與縮容

預設會依序建立 Pod（0 → 1 → 2），前一個 Running 且 Ready 之後才建下一個；縮容時反過來，從編號最大的開始刪。這讓「先起 primary、再起 replica」這類需求變得簡單。

## 和 Deployment 的比較

| | Deployment | StatefulSet |
|---|---|---|
| Pod 名稱 | 隨機 | 固定編號（`web-0`、`web-1`…） |
| 網路識別 | 透過 Service 負載平衡，個別 Pod 沒有固定 DNS | 每個 Pod 有固定 DNS |
| 儲存 | 通常共用一個 PVC 或不帶儲存 | 每個 Pod 自己一個 PVC |
| 建立／縮容順序 | 同時進行 | 預設依序 |
| 適合 | 無狀態的 Web / API | 資料庫、訊息佇列、分散式協調服務 |

## Pod 管理策略

用 `spec.podManagementPolicy` 設定，只影響**建立和縮容**的順序，不影響滾動更新。

### OrderedReady

預設值。照順序一個一個來：前一個 Pod Running 且 Ready，才建立下一個；縮容時從最大編號開始，前一個完全終止才刪下一個。

### Parallel

所有 Pod 同時建立、同時刪除，不等前一個 Ready。適合「需要固定身分和儲存，但副本之間沒有啟動先後關係」的服務，擴縮容會快很多。

## 一個最小範例

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx
spec:
  clusterIP: None          # headless Service：每個 Pod 才會有自己的 DNS
  selector:
    app: nginx
  ports:
    - port: 80
      name: web
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  serviceName: nginx       # 對應上面的 headless Service
  replicas: 3              # 產生 web-0、web-1、web-2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
              name: web
          volumeMounts:
            - name: data
              mountPath: /usr/share/nginx/html
  volumeClaimTemplates:    # 每個 Pod 各自一個 PVC：data-web-0、data-web-1…
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 1Gi
```

套用後可以用 `kubectl get pods -l app=nginx` 看到依序出現的 `web-0`、`web-1`、`web-2`，用 `kubectl get pvc` 看到各自的 `data-web-N`。

## 要注意的地方

- **刪除 StatefulSet 時，PVC 預設不會一起刪。** 這是為了保護資料，但用完要記得自己清理。保留或刪除的行為可以用 `spec.persistentVolumeClaimRetentionPolicy` 調整。
- **一定要搭配 headless Service**（`clusterIP: None`），並在 `serviceName` 指定它，每個 Pod 才有固定的 DNS。
- **刪除 StatefulSet 不保證 Pod 會依序終止。** 如果服務需要有序關閉，先把 `replicas` 縮到 0，再刪除 StatefulSet。

## 下一篇

（二）會講 Kueue 怎麼處理 StatefulSet。
