# 分享文

## 【短版】

「熱狗算不算三明治？」

這是 UC Berkeley 講師 Frank Coyle 在 AI Engineer Code Summit 上，講到 AI agent 護欄時丟給全場的問題。

背景是：大型語言模型是機率式的，會產生看起來對、其實和公司資料對不上的答案。Coyle 的解法是在外面加一層邏輯：先把詞彙定義講好，再用本體與知識圖譜替 agent 把關。

🔁 把 agent 迴圈攤開成資料流，在工具執行前、執行後各插一道檢查；Claude Code 的 hooks 就是現成的插入點
🪜 一把四階梯子：先對齊詞彙表，再定類別與屬性，再放進實際事實，最後才是強制執行的規則
🧾 投影片用同一個退款 agent 示範：先擋掉格式錯的呼叫，再擋掉缺欄位的資料，最後查出 agent 把下單的人講錯了

聽完最大的收穫：寫護欄之前，先吵完「什麼算退款」再說。

AI導讀：https://lushinshang.github.io/coyle-ontologies-guardrails/
影片（英文）：https://www.youtube.com/watch?v=438fSpJ-FjE
