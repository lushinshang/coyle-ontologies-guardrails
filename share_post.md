# 分享文

## 【短版】

「熱狗算不算三明治？」

這是 UC Berkeley 講師 Frank Coyle 在 AI Engineer Code Summit 上，講到 AI agent 護欄時丟給全場的問題。

背景是：大型語言模型是機率式的，會產生看起來對、其實和公司資料對不上的答案，例如把 Ana 下的訂單說成 Raj 下的。Coyle 的解法是在外面加一層邏輯：先把詞彙定義講好，再用本體與知識圖譜替 agent 把關。

🔁 把 agent 迴圈攤開成資料流，在工具執行前、執行後各插一道檢查；Claude Code 的 hooks（工具執行前後會自動觸發的自訂程式）就是現成的插入點
🪜 一把四階梯子：先讓大家對「退款」「損壞」用同一套說法，再定出類別與關係讓機器能推論，再放進實際的訂單與顧客資料，最後才是強制執行的規則
🧾 投影片用同一個退款 agent 示範：agent 想退 900、上限只有 500，呼叫當場被擋；想寫入一筆沒有對應訂單的退款，寫入被拒；說「訂單 A-91 是 Raj 下的」，一查圖譜是 Ana，回答被攔下

說穿了很老派：寫護欄之前，團隊先把「什麼算退款」吵清楚。至於熱狗算不算三明治，留給你們家烤肉時吵（笑）。

AI導讀：https://lushinshang.github.io/coyle-ontologies-guardrails/
AI投影片中譯：https://lushinshang.github.io/coyle-ontologies-guardrails/slides-zh.html
影片（英文）：https://www.youtube.com/watch?v=438fSpJ-FjE
