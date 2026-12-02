---
title: "OpenTelemetry Python"
date: 2026-09-01
weight: 40
featured: 4
description: "修正 SimpleFixedSizeExemplarReservoir 的 off-by-one（Algorithm R 蓄水池抽樣），並研究 contrib 套件的形式化驗證切入點。"
tech: ["Python", "OpenTelemetry", "Metrics", "TLA+"]
status: "Contributor"
github: "https://github.com/open-telemetry/opentelemetry-python"
---

在 [opentelemetry-python](https://github.com/open-telemetry/opentelemetry-python) 送了 PR #5462：`SimpleFixedSizeExemplarReservoir` 的蓄水池抽樣（Algorithm R）有一個 off-by-one，會讓 exemplar 的抽樣機率偏掉。

另外在 opentelemetry-python-contrib 找形式化驗證的目標，替 opamp-client、ASGI middleware、asyncio / threading 的 context propagation 寫了 TLA+ 建模草稿。
