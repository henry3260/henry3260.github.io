---
title: "airflow-doctor"
date: 2026-09-06
weight: 40
featured: 4
description: "一個 CLI：告訴你某個 Airflow task instance 為什麼卡在現在的狀態——從 scheduler、pool、executor 到 worker 一層一層排查。"
tech: ["Python", "CLI", "Airflow"]
status: "Side project"
# TODO: 確認 repo 網址後取消註解
# github: "https://github.com/henry3260/airflow-doctor"
---

Task 卡在 `queued` 或 `scheduled` 是 Airflow 使用者最常問的問題之一，但原因可能藏在任何一層。airflow-doctor 把排查流程寫成工具：

1. **Scheduler**：DAG 是否被暫停、是否超過 `max_active_runs` / `max_active_tasks`
2. **Pool**：slot 是否用完
3. **Executor**：是否已送出、送去哪裡
4. **Worker**：是否有 worker 在接這個 queue

每一層給出「卡住的可能原因」與下一步建議。
