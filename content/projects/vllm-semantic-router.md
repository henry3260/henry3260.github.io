---
title: "vLLM Semantic Router"
date: 2026-12-02
weight: 30
featured: 3
description: "vLLM 生態系的 LLM 語意路由器。修 Model runtime、CLI、Kubernetes Operator 的 bug，並補上 System One auto 路由與 Model Catalog 的功能。"
tech: ["Go", "Python", "Kubernetes Operator", "LLM Routing"]
status: "Contributor"
github: "https://github.com/vllm-project/semantic-router"
---

[vLLM Semantic Router](https://github.com/vllm-project/semantic-router) 依請求內容把 LLM 請求分派到最合適的模型與後端。

截至 2026-12，我在上游 merge 了 30 個 commit（21 個 bug fix、7 個 feature、文件與測試若干），主要落在：

- **Model runtime**：Decision 3.0 / Vela 3.x 讀取長輸入時的上限處理、載入缺少 `special_tokens_map.json` 的 task_heads 套件、啟動時拒絕超出範圍的 serve 參數
- **CLI**：TLS listener 推導 https URL、port-forward 到 chart 建立的 Router Service、追蹤超過五個 Kubernetes log stream
- **Operator**：不再把明確設定的 `false` / `0` 欄位重設成 CRD 預設值、只 reconcile 自己的 annotations、未指定時使用 default ServiceAccount
- **路由與 API**：listener 的 API prefix 與 grant 套用到正確路徑、串流多選請求在 dispatch 階段就拒絕
- **System One auto**：支援 Set / Span 類問題的路由與驗證
- **Model Catalog**：驗證 Ollama 作為後端，加入 Kimi K3.1 Pro、Meituan LongCat

完整清單見 [我的 PR](https://github.com/vllm-project/semantic-router/pulls?q=is%3Apr+author%3Ahenry3260)。
