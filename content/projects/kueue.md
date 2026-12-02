---
title: "Kueue"
date: 2026-11-01
weight: 20
featured: 2
description: "Kubernetes 原生的 job 佇列系統。擔任 scoped reviewer（kueuectl 與 testing），投入 LeaderWorkerSet / StatefulSet 整合與 kueuectl，並提出 MultiKueue 支援 SparkApplication。"
tech: ["Go", "Kubernetes", "Batch Scheduling", "MultiKueue"]
status: "Scoped Reviewer"
github: "https://github.com/kubernetes-sigs/kueue"
---

[Kueue](https://github.com/kubernetes-sigs/kueue) 是 Kubernetes SIGs 底下的批次工作佇列系統，負責配額、排隊與（多叢集）派送。

我在這裡的方向：

- **LeaderWorkerSet / StatefulSet 整合**：持續修 bug、補行為，目標是之後成為這兩塊的 reviewer
- **Scoped reviewer**：負責 kueuectl（Kueue 的 CLI）與 testing 相關程式碼的 review
- **MultiKueue × SparkApplication**：開了 [#18107](https://github.com/kubernetes-sigs/kueue/issues/18107)，提議分工——我做 Kueue 端，spark-operator 的 k8s 版本升級由其他貢獻者處理
