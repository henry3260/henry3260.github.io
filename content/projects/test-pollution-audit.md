---
title: "test-pollution-audit"
date: 2026-09-07
weight: 50
featured: 5
description: "用 AST 掃描 pytest 測試，抓出會洩漏共享狀態的寫法：DB、環境變數、檔案系統、全域變數與沒收尾的 patcher。"
tech: ["Python", "pytest", "AST", "Claude Skill"]
status: "Side project"
# TODO: 確認 repo 網址後取消註解
# github: "https://github.com/henry3260/test-pollution-audit"
---

測試單獨跑會過、一起跑就壞，通常是「測試污染」：某個測試改了共享狀態卻沒有還原。

test-pollution-audit 是一個 Claude skill，靜態掃描測試檔的 AST，標出這幾類高風險寫法：

- 直接寫 DB 卻沒有 rollback / fixture 清理
- 修改 `os.environ` 沒有用 `monkeypatch`
- 在固定路徑寫檔，而不是 `tmp_path`
- 修改模組層級的全域變數
- `patch(...).start()` 之後沒有 `stop()`

第一版用 Apache Airflow 上游 `airflow-core/tests/unit/cli` 做校準。
