# 延伸閱讀｜AI 時代的團隊協作與新人培育

更新：2026-12-06

業界的共識正在成形：AI 吃掉的雜務，正是新人過去的學徒訓練，所以學徒制必須「刻意重建」。這份資源地圖依用途分類，每項附一句可用在哪裡。標「我的分析」的段落是授課教師的判斷，不是資料來源的結論。

## 現況證據：新人的位置正在縮小

| 資源 | 重點 | 適合用在 |
| --- | --- | --- |
| [Stanford Digital Economy Lab〈Canaries in the Coal Mine?〉](https://digitaleconomy.stanford.edu/publications/canaries-in-the-coal-mine/) | 以 ADP 薪資資料分析：AI 曝險最高職業中，22–25 歲軟體開發者就業相對下降約 13%，資深者穩定或成長。作者自稱是描述性指標，不是因果估計 | 看就業市場現實；也是「相關 vs. 因果」的教材 |
| [WEF：當 AI 重塑入門工作，資深開發者從哪裡來？](https://www.weforum.org/stories/artificial-intelligence/as-ai-reshapes-entry-level-software-jobs-where-will-senior-developers-come-from/) | 1,500 多名開發者的調查中，54% 資深者同意 AI 讓初階角色變得不重要；初階者最希望加強實際專案經驗 | 討論「學校該教什麼」 |

## 台灣的對照：看似矛盾的數據

| 資源 | 重點 | 適合用在 |
| --- | --- | --- |
| [104 人力銀行：6.7 萬個 AI 職缺歡迎新鮮人（2026-04）](https://blog.104.com.tw/104data-fresh-graduate-ai-position/) | 2026 年第一季歡迎新鮮人的 AI 相關職缺超過 6.7 萬個，62% 不限科系；應用端職缺數超過研發類 | 和 Stanford 研究對照討論 |
| [104 職場力：2026 新鮮人求職 5 大關鍵（2026-05）](https://blog.104.com.tw/2026-fresh-graduate-job-search-trends/) | 新鮮人就業調查：39% 不了解自己興趣與適合職務，29% 擔心缺乏工作經驗；附講座簡報下載 | 職涯輔導素材 |

**為什麼台美資料看起來矛盾**（我的分析）：Stanford 研究看的是 AI 曝險職業中 22–25 歲的實際就業人數；104 看的是標示「AI 相關」且歡迎新鮮人的職缺刊登數。前者衡量「既有工作被取代」，後者衡量「新類型工作被創造」，兩者可以同時為真。另外，職缺刊登不等於實際錄取，人力銀行的新聞稿也有招攬求職者的動機。

## 解方模型：如何刻意重建學徒制

| 資源 | 重點 | 適合用在 |
| --- | --- | --- |
| [Futurum：Microsoft 的 preceptorship 模型](https://futurumgroup.com/insights/microsoft-leaders-have-an-answer-to-ai-gutting-the-developer-pipeline/) | Russinovich 與 Hanselman 2026 年提出：資深導師與新人 1 比 3 到 5 配對，AI 預設蘇格拉底式引導而非直接給程式碼，每期至少一年 | 最完整的制度設計，可轉成畢專指導制度 |
| [The New Stack：一年沒招任何新人的團隊](https://thenewstack.io/?p=22845052) | 2026 年 12 月第一線經理自述：用驗證系統取代導師制，作者坦言對導師這塊最不滿意、還沒有更好的答案 | 反面案例 |
| [Addy Osmani：AI 不會殺死初階工程師，但你的招募策略可能會](https://addyo.substack.com/p/ai-wont-kill-junior-devs-but-your) | 初階角色在演變而非消失，從第一天就要求更高層次的思考 | 樂觀觀點，用來平衡悲觀論述 |
| [Redgate Simple Talk：AI 如何改變初階與資深角色](https://www.red-gate.com/simple-talk/?p=114540) | 導師制從教語法轉向教判斷；讓新人擁有小功能、解釋設計決策、寫測試、診斷失敗 | 可直接轉成作業要求 |
| [DEV：AI 正在殺死初階角色，我們如何拯救它](https://dev.to/jakkie_koekemoer/ai-is-killing-the-junior-role-here-is-how-we-save-it-33cc) | 指定小型「禁用 AI」任務，強迫先建立心智模型 | 對應認知心理學的「合意困難」 |

## 設計團隊與 AI 協作的研究

| 資源 | 重點 | 適合用在 |
| --- | --- | --- |
| [Li, Hou & Lin〈Vibe Coding for Product Design〉](https://arxiv.org/abs/2509.10652) | 訪談 22 位產品團隊成員，探討 vibe coding 如何重組設計與開發的流程和分工 | 設計師角色邊界的討論 |
| [Telerik 2025 AI 設計開發工作流程報告](https://www.telerik.com/ai-design-development-workflows-report-2025) | 38% 仍要花時間修正不一致的 AI 產出，36% 表示結果不符合設計系統規範 | 說明為什麼要檢查設計 token |
| [Southampton：雙人設計師與 LLM 協作](https://eprints.soton.ac.uk/511642/1/role_llm_software_design_FINAL.pdf) | 雙人設計師搭配 LLM 時，太早接觸 AI 回應會產生錨定效應，限縮探索 | 「錨定效應」的現場案例 |
| [McComb, Boatwright & Cagan（ICED 2023）](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/E8FFBB060C1D90D6CF000ECBCF0C3432/S2732527X23001918a.pdf/focus-and-modality-defining-a-roadmap-to-future-ai-human-teaming-in-design.pdf) | 提出 AI–人類團隊 2×2 矩陣，作為設計團隊中 AI 角色的分類框架 | 理論框架 |
| [Cavallin & Spagnol〈When Designers Sweat〉（CHI 2026）](https://air.iuav.it/retrieve/81d28286-2fd1-4a8c-b558-8f1c963a4d8a/CHI_2026.pdf) | 設計師與生成式 AI 的互動困難和最終設計品質顯著相關，可分為流暢、問題、調適三類型 | 研究方法參考 |

## 對畢業專題的意義（我的分析）

1. **你們正是「金絲雀」族群。** 入門設計與前端工作同樣是 AI 擅長的範圍，畢業時最基礎的那一層工作可能已經被壓縮。
2. **最該練的是可轉移的判斷力。** 驗證、使用者研究、意象判斷，都是 AI 較難取代、也是 Google DORA 研究指出能放大 AI 效益的能力（「以使用者為中心」是其中一項）。
3. **畢專可以試行 preceptorship。** 由研究生或業師帶 3 到 5 組，AI 設為「先引導、後給答案」模式。

