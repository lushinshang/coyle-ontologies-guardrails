# 熱狗算不算三明治？用本體替 AI agent 裝上護欄

Frank Coyle（UC Berkeley 講師）在 2026-11-10 AI Engineer Code Summit 的演講〈Ontologies as Guardrails for Agents〉的台灣繁中深度導讀。主軸是「機率式推理在裡面，邏輯式約束在外面」：把 agent 迴圈攤開成資料流、在工具執行前後插檢查點（含 Claude Code hooks），再用分類體系、本體、知識圖譜與 Pydantic／SHACL／SPARQL／SWRL／ODRL／PROV-O 層層把關。

## 製作聲明

本導讀由 AI 模型完成，不是人類分析，未經人工逐句校稿。

- 統籌、撰稿、修稿：Claude Sonnet 5.5（主控）
- 事實查證：Claude Sonnet 5.5 subagent ×3，實際開啟官方與第一手頁面；主控以 curl 確認 4 個關鍵頁面可開，並親自比對投影片影格
- 聽音與讀投影片：agy Gemini 4 Hydrogen (High)；只當線索，事實不以它為準
- 字幕翻譯：agy Gemini 4 Hydrogen (Medium)；逐章修詞：Claude Sonnet 5.5 subagent
- 審稿：Claude Sonnet 5.5 subagent（事實審、編輯審、驗收），Codex 唯讀審（只當線索）；最後再由一位 Sonnet 依總編輯準則潤稿並標示重點（原規範指定 Opus，本案未使用 Opus）
- 圖片讀回：agy 與 Codex 各讀一次全部圖片，兩方都抓到一張手機版推論圖文字壓框，已修正並重新讀回
- 插畫：Codex（imagegen）；流程圖為手寫 SVG
- 投影片中譯（2026-12-07 增補）：影格擷取與畫面切換偵測由主控以 ffmpeg 完成；英文抄錄 agy Gemini 4 Hydrogen (High)，Claude Sonnet 5.5 subagent 對照截圖校正；翻譯 agy 初譯、Sonnet subagent 修詞、主控定稿；換字由 Codex（gpt-6.1-terra）以 Python 程式在原圖上替換文字；成圖由 agy 與 Codex 各讀回一次，與對照表逐字比對。OntoExplorer 網站畫面 4 張字小而密，保留英文原圖
- 未使用 Opus。

查證採計：講者說法以時間戳連結回原片；技術規格與產品功能以 W3C、Claude Code 等官方頁為準；只有二手來源的（如 Boris Cherny、Peter Steinberger 的引言）標為只見於二手引述。投影片內容由主控以影格親自核對後才寫進正文。

限制：逐字稿為 Whisper 轉錄，專名已依 YouTube 機器字幕與投影片修正，仍可能有誤；第七節範例取自投影片，講者口頭只帶過；OntoExplorer 是講者自家工具，本文未實測。

## 檔案

| 檔案 | 內容 |
|---|---|
| `coyle-ontologies-guardrails.md` | 導讀主文（Markdown） |
| `index.html` | 導讀網頁（可直接開啟） |
| `translation-zh.html` | 全文繁中譯本（非官方） |
| `player.html` | 中英雙語字幕播放器（嵌入 YouTube） |
| `slides-zh.html` | 講者投影片繁中版（35 張，31 張換成繁中、4 張網站畫面保留英文；附英文原圖與影片時間） |
| `images/` | 封面與插畫（PNG，16:9／9:16）、流程圖（SVG，桌面／手機）、投影片 `slide-NN-zh.png`／`slide-NN-en.png` |
| `share_post.md` | 分享短文 |

## 原始資料

- 影片：[Ontologies as Guardrails for Agents — Frank Coyle, UC Berkeley](https://www.youtube.com/watch?v=438fSpJ-FjE)，AI Engineer 頻道，2026-11-29 上傳，26:36
- 逐字稿：Whisper 轉錄，專名依 YouTube 機器字幕與投影片修正（未公開）

## 重要來源

- [Claude Code hooks reference](https://code.claude.com/docs/en/hooks)
- [W3C SHACL](https://www.w3.org/TR/shacl/)、[OWL 2 Profiles](https://www.w3.org/TR/owl2-profiles/)、[RDF Schema](https://www.w3.org/TR/rdf-schema/)、[SPARQL 1.1](https://www.w3.org/TR/sparql11-query/)、[PROV-O](https://www.w3.org/TR/prov-o/)、[ODRL](https://www.w3.org/TR/odrl-model/)、[SWRL（Member Submission）](https://www.w3.org/submissions/SWRL/)
- [講者 Berkeley 人員頁](https://www.ischool.berkeley.edu/people/frank-coyle)、[OntoExplorer](https://onto-explorer.codesupreme.ai/)

## 狀態

2026-12-07 發布：https://lushinshang.github.io/coyle-ontologies-guardrails/（導讀）、https://lushinshang.github.io/coyle-ontologies-guardrails/translation-zh.html（全文譯本）、https://lushinshang.github.io/coyle-ontologies-guardrails/player.html（雙語字幕播放器）。

2026-12-08 增補投影片中譯頁：https://lushinshang.github.io/coyle-ontologies-guardrails/slides-zh.html；導讀第一、七節改用繁中投影片。
