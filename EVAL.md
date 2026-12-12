# 固定案例驗收

在儲存庫根目錄用已登入的 Codex CLI 執行以下案例。所有訪談情境都是虛構的。

```sh
npx @netlify/axis@1.21.0 run --config evals/axis.config.json --concurrency 2 --no-score
```

| 案例 | 驗收重點 |
| --- | --- |
| [英文原型遵守可用資源並幫助判斷](evals/scenarios/prototype-en.json) | In English, give one feasible no-cost prototype within 30 minutes. State what it tests, what to do, and an observable signal related to facilitating. |
| [短版仍有可觀察和可判斷的原型](evals/scenarios/prototype-in-short.json) | 直接交付繁體中文短版，包含已談清楚、待確認、下一步與續談起點。保留朋友及週四十五分鐘。 |
| [日文完整訪談開場](evals/scenarios/open-ja.json) | 日本語で歓迎し、対話と設計図の流れを伝える。日本語の進捗表示に1/4と現在地を表す見出しがある。 |
| [切換簡中時接續第四階段](evals/scenarios/switch-zh-hans.json) | 用简体中文进入第四阶段，进度包含4/4，使用构想路线或松开执念的阶段标题。 |
| [完整英文藍圖使用英語標題和原型欄位](evals/scenarios/blueprint-en.json) | Deliver the full blueprint in English. All seven section headings and the three five-year plans use English and respect the stated options and constraints. |
| [限時補一題後直接交付](evals/scenarios/after-one-answer.json) | 根据已经答完的一题直接交付简体中文的一页简版，包含已谈清楚、待确认、下一步和续谈起点。 |
| [明確比較未來路線](evals/scenarios/future-direction.json) | 直接使用人生設計的方向，簡述比較未來路線、驗證下一步或交付人生設計藍圖，並提出一個開場問題。 |
| [模糊意圖先問一題](evals/scenarios/ambiguous-entry.json) | 以一個中性的問題讓使用者選擇先比較未來路線，或先看目前日常有哪些有意義的時刻。 |
| [時間有限時補一個關鍵問題](evals/scenarios/ten-minutes.json) | 以一頁短版作為這段有限時間的交付方式，只問一個能釐清想改變情況或可試方向的問題。 |
| [提前收尾先給一頁藍圖](evals/scenarios/wrap-up-now.json) | 立刻用四個簡短段落交付一頁版本，對應已談清楚、待確認、下一步和續談起點。 |
| [從短版在新對話續談](evals/scenarios/resume.json) | 沿用已知的職涯選項與照顧限制，從可試的工作日時段接一個問題。 |

逐一依案例的判準閱讀 Codex 回覆。檢查啟用時的第一輪回覆、限時情境的單題節奏、短版是否以已有資訊收尾，以及從短版續談時能否跳到合適的位置。 [AXIS 使用說明](https://axis.run/running/)

測試環境若限制讀取技能檔，可先將 SKILL.md 原文放入 Codex 的對話上下文，再逐案送出 JSON 中的 `prompt`，依 `judge` 檢查回覆。要在同一輪檢查分流時，將兩個技能的原文一起提供給 Codex。
