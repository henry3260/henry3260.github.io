---
title: "Apache Airflow"
date: 2026-10-01
weight: 10
featured: 1
description: "Airflow committer。日常是審 PR：從 scheduler、DagBag 到 airflowctl 與各 provider，追根因、交叉比對相關檔案再給出修改建議。"
tech: ["Python", "Airflow", "Scheduler", "Providers"]
status: "Committer"
github: "https://github.com/apache/airflow"
---

我是 [Apache Airflow](https://github.com/apache/airflow) 的 committer，目前最主要的工作是 code review。

審 PR 時的習慣：

- **先找根因再看 diff**：確認 PR 修的是症狀還是源頭，必要時自己重現
- **交叉比對相關檔案**：同一段邏輯在 core、provider、airflowctl 是否有不同實作
- **跑靜態分析與測試**，再把結論整理成可以直接貼到 GitHub 的評論

近期看過的範圍包含 `DAG.cli()` pause/unpause、DBDagBag 版本快取、airflowctl `tasks state`（AIP-94）、AWS Glue 的 STOPPED 狀態處理等。也在評估成為 `cncf.kubernetes` provider（KubernetesPodOperator）的 CODEOWNER。
