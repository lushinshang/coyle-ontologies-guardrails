---
title: 熱狗算不算三明治？用本體替 AI agent 裝上護欄
subtitle: Frank Coyle 在 AI Engineer Code Summit 談 Ontologies as Guardrails for Agents：機率式的模型放在裡面，邏輯式的約束放在外面
date: 2026-12-07
language: zh-Hant-TW
sources:
  - type: 影片
    title: Ontologies as Guardrails for Agents — Frank Coyle, UC Berkeley（AI Engineer，2026-11-29 上傳）
    url: https://www.youtube.com/watch?v=438fSpJ-FjE
  - type: 逐字稿
    title: 同場演講 Whisper 轉錄 SRT（本機，專名已依機器字幕與投影片修正）
---

# 熱狗算不算三明治？用本體替 AI agent 裝上護欄

> 本導讀的分析與撰稿由 AI 模型完成，不是人類分析，也沒有經過人工逐句校稿。模型分工與限制見文末〈製作說明〉。

![一個半透明玻璃盒裡是一團光點組成的霧狀雲，盒外被節點與細線組成的網格框架圍住，幾個小機器人沿著網格走動](images/hero-16x9.webp)
*盒中大腦被一層網格圍住，小機器人沿著網格巡邏。示意插畫，本文製作。*

客服 agent 回覆客人：「訂單 A-91 是 Raj 下的。」這句話文法通順、欄位齊全，任何格式檢查都挑不出毛病，偏偏公司資料裡這張訂單的顧客是 Ana。這是 Frank Coyle 投影片上的示範情境，也是這場 26 分鐘演講想處理的問題：**模型產出的東西看起來對，卻和這個領域已知的事實或規則對不上**。

Coyle 給的解方聽起來很老派：本體（ontology，替一個領域正式定好有哪些類別、彼此是什麼關係）、知識圖譜、語意網那一整套標準與工具。在 Coyle 看來，這些東西放到今天反而剛好，因為大型語言模型本來就是機率式的，總得有一層邏輯式的東西把關。投影片上只用一句話講完：**機率式推理在裡面，邏輯式約束在外面**。

## 三十秒版

- Coyle 的看法：大型語言模型不像資料庫那樣存放、查詢事實，它在嵌入向量（把文字轉成一長串數字、用來表示意思的座標）構成的空間裡找最可能的答案；幻覺是這種機率式系統的一部分。
- 讓人緊張的是迴圈：模型能決定下一步要呼叫哪個工具、再看結果決定下一步，等於握有迴圈的控制權。
- 把 agent 迴圈攤開成資料流，就能在「工具執行前」與「工具執行後」各插一道檢查；Claude Code 的 hooks（在工具執行前後等時間點自動觸發的自訂處理程式）是現成的插入點。
- 建本體之前先吵清楚定義（熱狗算不算三明治），順序是：分類體系 → 本體 → 知識圖譜 → 護欄。
- 不必從零開始：Schema.org、FOAF、SKOS、PROV-O 這些既有詞彙可以直接借用；Coyle 做了一個自家工具 OntoExplorer 幫忙找詞。
- 投影片用同一個退款 agent 示範一路把關：先擋格式錯的呼叫、再擋形狀不對的資料、對照已知事實、依政策推導能不能自動核准、檢查權限，最後留下稽核紀錄（工具名稱見第七節）。

## 講者與這場演講

Frank P. Coyle 在投影片上的署名是 UC Berkeley；Berkeley 資訊學院的[人員頁](https://www.ischool.berkeley.edu/people/frank-coyle)列為講師（Lecturer），AI Engineer 的[講者頁](https://ai.engineer/speakers/frank-coyle)寫的身分是講師，也是一家 AI 教學事業的創辦人。演講在 2026 年 11 月 10 日的 AI Engineer Code Summit（舊金山）「Agents and Software Factories」議程發表，影片於 11 月 29 日上傳到 [AI Engineer 頻道](https://www.youtube.com/watch?v=438fSpJ-FjE)。

開場 Coyle 回憶 1983 年來舊金山參加 West Coast Computer Faire，那時大家圍著晶片興奮，就像現在圍著 AI 一樣（[00:36](https://www.youtube.com/watch?v=438fSpJ-FjE&t=36s)）。（這段回憶的年份有幾處混在一起，見第八節。）

## 一、機率在裡面，邏輯在外面

Coyle 把今天的 AI 拆成兩條血脈（[01:43](https://www.youtube.com/watch?v=438fSpJ-FjE&t=103s)）。一條是 agent：從 John McCarthy 提出「人工智慧」一詞、Marvin Minsky 的《心智社會》（Society of Mind）一路下來，相信智慧由許多自主個體組成，而不是單一整體。另一條是本體：從亞里斯多德談「存在」，到投影片引用的蒯因名言「存在就是作為約束變項的值」（to be is to be the value of a bound variable）（[02:32](https://www.youtube.com/watch?v=438fSpJ-FjE&t=152s)）。Coyle 再引用 Gruber 的定義：本體是「對共享概念化的形式化規格」（[02:34](https://www.youtube.com/watch?v=438fSpJ-FjE&t=154s)）。

兩條線在今天會合，名字叫神經符號 AI（neuro-symbolic AI）（[02:50](https://www.youtube.com/watch?v=438fSpJ-FjE&t=170s)）。投影片上的分工寫得很清楚：agent 是機率引擎，「它提議」；本體是形式化的護欄，「它准許」。Coyle 說，有一種理解方式是「probabilistic reasoning on the inside, logical constraints on the outside」（[03:12](https://www.youtube.com/watch?v=438fSpJ-FjE&t=192s)）。

![投影片「匯流：神經符號 AI」繁中版：左邊 agent 是機率式引擎，強大但不確定，「它提議」；右邊本體是形式化的護欄，可信但僵硬，「它准許」；下方寫著機率式推理在內，邏輯約束在外](images/slide-03-zh.webp)
*講者投影片（約 02:50），英文由 AI 換成繁中；全部 35 張見[投影片中譯](slides-zh.html)。*

為什麼需要外層那一圈？Coyle 的回答很直接：**LLM 不存事實，它不是資料庫**（[03:53](https://www.youtube.com/watch?v=438fSpJ-FjE&t=233s)）。模型讀進了網路、文件、書，這些知識住在一個由嵌入向量定義的多維空間裡，模型在那裡找最可能的答案，而不是去查一筆紀錄（[04:17](https://www.youtube.com/watch?v=438fSpJ-FjE&t=257s)）。所以在 Coyle 看來，**幻覺不是缺陷，是系統的一部分**，因為它本來就是機率式的（[04:41](https://www.youtube.com/watch?v=438fSpJ-FjE&t=281s)）。

Coyle 拿人類自己來比：人也不是事實機器，會夢想未來、想像不在眼前的事（[04:51](https://www.youtube.com/watch?v=438fSpJ-FjE&t=291s)）。接著替 LLM 定了一個貫穿全場的形象：盒中大腦，token 進、token 出，就是這樣而已（[05:04](https://www.youtube.com/watch?v=438fSpJ-FjE&t=304s)）。

## 二、會跑迴圈，才是讓人緊張的地方

既然只是盒中大腦，大家在緊張什麼？Coyle 的答案是：**這些小傢伙會跑迴圈**（[05:41](https://www.youtube.com/watch?v=438fSpJ-FjE&t=341s)）。

Coyle 把時間拉回程式語言的論戰年代：COBOL 說自己最適合資料、FORTRAN 說自己最適合科學、Lisp 說自己是 AI 的語言。後來 Böhm 與 Jacopini 證明，只要有循序、條件判斷和迴圈，就足以表達任何可計算的東西（[06:24](https://www.youtube.com/watch?v=438fSpJ-FjE&t=384s)）。如今**人們把迴圈的控制權交給了 LLM，而它理論上能做任何可計算的事**，所以大家才會緊張；Coyle 補了一句，真正的問題在於使用它的人（[06:47](https://www.youtube.com/watch?v=438fSpJ-FjE&t=407s)）。

Coyle 也引了兩句業界的話，說明迴圈已經成為新典範：Claude Code 的負責人 Boris Cherny 說「我的工作就是寫迴圈」，OpenClaw 的作者 Peter Steinberger 說「要設計能向你的 agent 發出提示詞的迴圈」（[07:05](https://www.youtube.com/watch?v=438fSpJ-FjE&t=425s)）。

然後 Coyle 打開迴圈內部（[07:37](https://www.youtube.com/watch?v=438fSpJ-FjE&t=457s)）。盒中大腦坐在桌上，四周圍著一群小人，那是 Python 程式碼。程式把你的提示詞轉成 token 餵給模型，同時告訴它手邊有哪些工具；模型回答該用哪個工具、參數是什麼，但它自己什麼也做不了，真正動手的是程式碼（[08:00](https://www.youtube.com/watch?v=438fSpJ-FjE&t=480s)）。程式跑完工具、把結果送回去，模型再把結果包裝成一段客氣的回覆（[08:46](https://www.youtube.com/watch?v=438fSpJ-FjE&t=526s)）。投影片底下有一行字點出風險所在：**agent 會盲目照 LLM 說的做，不管對錯**，而這正是本體能幫上忙的地方。

## 三、把迴圈攤開，護欄就有位置了

Coyle 的關鍵一步是把 while 迴圈攤平成資料流程圖（[09:09](https://www.youtube.com/watch?v=438fSpJ-FjE&t=549s)）。投影片上，一圈迴圈等於從左到右跑一次管線：收集脈絡、模型推理、呼叫工具、觀察結果、更新狀態。一旦看成資料流，步驟與步驟之間就出現了可以插檢查的縫，Coyle 稱為「設置護欄的機會」（[09:51](https://www.youtube.com/watch?v=438fSpJ-FjE&t=591s)）。

程式碼示範從呼叫 API 開始。模型每次停下來都會附上停止原因（[10:13](https://www.youtube.com/watch?v=438fSpJ-FjE&t=613s)），Coyle 說停止原因有好幾種，舉了三個基本例子：做完了、token 用完了，或是要你去跑一個工具（[10:21](https://www.youtube.com/watch?v=438fSpJ-FjE&t=621s)）。程式判斷停止原因不是 tool_use 就跳出迴圈，是的話就去執行工具（[10:49](https://www.youtube.com/watch?v=438fSpJ-FjE&t=649s)）。投影片上的程式碼在「執行工具」前後各插了一行：執行前的第一道關卡檢查工具呼叫的形狀，執行後的第二道關卡檢查結果是否說得通（[11:09](https://www.youtube.com/watch?v=438fSpJ-FjE&t=669s)）。

![agent 迴圈攤開成資料流：使用者提示、LLM、停止原因、護欄一檢查工具輸入形狀、執行工具、護欄二檢查結果語意，結果再送回 LLM](images/fig-loop-zh.svg)
*本文依講者 09:09–11:22 的說明與投影片整理。*

自己寫迴圈的人可以這樣插，用現成 agent 工具的人呢？Coyle 的答案是 hooks，並把 hook 直接比作「設置護欄的機會」（[11:41](https://www.youtube.com/watch?v=438fSpJ-FjE&t=701s)）。Coyle 以 Claude Code 這個工具為例：工作階段開始與結束、使用者送出提示詞、權限請求、工具執行前、工具執行後，這些時間點都會觸發事件，可以在設定裡掛上自己的處理程式，不用改動程式碼本身（[12:27](https://www.youtube.com/watch?v=438fSpJ-FjE&t=747s)）。每次工具要被呼叫之前會觸發 PreToolUse，可以攔下來處理；PostToolUse 則讓你在工具跑完後檢查結果（[12:43](https://www.youtube.com/watch?v=438fSpJ-FjE&t=763s)）。

![Claude Code 的 hook 事件：SessionStart、UserPromptSubmit、PreToolUse、PermissionRequest、PostToolUse、Stop、SessionEnd；中間五個是講者標出的護欄點](images/fig-hooks-zh.svg)
*本文依講者 11:31–13:08 與投影片整理；投影片另把 SubagentStop 標為重點，圖中未列。*

Coyle 提醒 Anthropic 會隨時間調整這些事件（[11:48](https://www.youtube.com/watch?v=438fSpJ-FjE&t=708s)）。投影片上列了八大類、三十多個事件，橘色標出的重點是：篩檢提示詞、攔下呼叫、核准、檢查結果、守住收尾。

## 四、熱狗算不算三明治

講完迴圈，Coyle 宣布進入本體，先丟出一個「非常重要的本體論的問題」：熱狗算不算三明治（[14:07](https://www.youtube.com/watch?v=438fSpJ-FjE&t=847s)）？

Coyle 說在芝加哥講過一部分內容後，有位聽眾上前分享：家裡烤肉忘了買熱狗麵包，先生說拿兩片麵包夾著就好，兩人為了「什麼才叫熱狗」差點吵到婚姻破裂（[14:12](https://www.youtube.com/watch?v=438fSpJ-FjE&t=852s)）。笑話背後的道理很實際：**建本體或知識庫時，第一件事是把定義擺好，讓所有人同意同一套定義**（[14:51](https://www.youtube.com/watch?v=438fSpJ-FjE&t=891s)）。走進三明治店點火腿三明治，店員遞來熱狗，你會不高興。

![左邊是放在熱狗麵包裡的熱狗，右邊是夾在兩片吐司之間的熱狗，中間是一個問號形狀的空白對話泡泡](images/fig-hotdog-16x9.webp)
*同一根熱狗，換了麵包算不算同一種東西？定義沒先講好，系統就會各說各話。示意插畫，本文製作。*

Coyle 把整個工作排成一把四階梯子（[15:22](https://www.youtube.com/watch?v=438fSpJ-FjE&t=922s)）。最底層是分類體系：先對齊詞彙表，組織裡同一件事常有不同叫法，那就把同義詞定義清楚（[15:39](https://www.youtube.com/watch?v=438fSpJ-FjE&t=939s)）。往上是本體，定義類別與屬性，讓機器能推論；再往上是知識圖譜，放進領域裡實際的事實；最上層才是護欄，強制執行約束與規則（[15:51](https://www.youtube.com/watch?v=438fSpJ-FjE&t=951s)）。

![講者的四階梯子，由下往上：分類、本體、知識圖譜、護欄](images/fig-ladder-zh.svg)
*本文依講者 15:22–16:12 的說明整理。*

## 五、先借詞，再長出自己的

很多人卡在起步，Coyle 坦言這也是自己正在處理的問題（[16:21](https://www.youtube.com/watch?v=438fSpJ-FjE&t=981s)）。建議是先借用現成的本體（[16:32](https://www.youtube.com/watch?v=438fSpJ-FjE&t=992s)）：FOAF（Friend of a Friend）原本為了描述社群網路裡的人際知識，Schema.org 定義了訂單、顧客這類常見的商業詞彙，SKOS 用來定義概念並把它們排成上下層（[18:10](https://www.youtube.com/watch?v=438fSpJ-FjE&t=1090s)）。投影片上的例子是一個網路商店：顧客 Ana 用 FOAF 描述成「人」，再用 Schema.org 的 customer 屬性連到她的訂單；退款理由「損壞」則用 SKOS 掛在「問題」底下。

Coyle 把這比作專家系統，自己早年也參與過，說它們後來沒落是因為擴展不了；但這次不必擴展專業知識，專業知識就是組織自己定義的流程規則（[16:57](https://www.youtube.com/watch?v=438fSpJ-FjE&t=1017s)）。做法可以由上而下，請專家定出細節；也可以由下而上，看客戶在問什麼、用什麼詞，那些詞就該進本體（[17:18](https://www.youtube.com/watch?v=438fSpJ-FjE&t=1038s)）。Coyle 以前常打籃球，所以替這套流程取名「本體擋拆」：先從既有詞彙挑出可用的詞（pick，在籃球裡也是擋人），再切（roll）進自己的結構完成灌籃（[17:43](https://www.youtube.com/watch?v=438fSpJ-FjE&t=1063s)）。

Coyle 隨後展示自家工具 OntoExplorer（[18:35](https://www.youtube.com/watch?v=438fSpJ-FjE&t=1115s)），放在網站 Code Supreme AI 上（[onto-explorer.codesupreme.ai](https://onto-explorer.codesupreme.ai/)），網站名稱是向 John Coltrane 的〈A Love Supreme〉致敬。依台上的示範，輸入一段領域描述或文件，工具會列出相關的既有本體與可用詞彙；Coyle 說幫概念取名往往是最難的部分（[19:28](https://www.youtube.com/watch?v=438fSpJ-FjE&t=1168s)）。示範畫面裡 FOAF 有 12 個詞和描述相符，也帶到 PROV-O：出處（provenance）記錄東西從哪來，核心有三個：實體、產生實體的活動，以及 agent（[20:06](https://www.youtube.com/watch?v=438fSpJ-FjE&t=1206s)）。Coyle 口頭說這裡的 agent 負責「驗證」；PROV-O 官方的定義是對活動或實體負有某種責任的一方，也不專指 AI agent（見第八節）。

## 六、從詞彙到推論

這一節的寫法都建立在 RDF 上。RDF 把每一筆知識寫成「主詞–述詞–受詞」三段，叫三元組，例如「Ana–訂購–馬克杯」；知識圖譜就是一大堆三元組連成的圖。RDFS（RDF Schema）和 OWL 是疊在 RDF 上的兩層詞彙，用來宣告類別、屬性和推論規則。

有了詞彙，下一步是排出階層（[20:33](https://www.youtube.com/watch?v=438fSpJ-FjE&t=1233s)）。Coyle 說人類就是愛階層，公司有、服務也有，這跟物件導向的子類別是同一回事：顧客是一種人，菁英顧客是一種顧客，所以也是一種人（[20:59](https://www.youtube.com/watch?v=438fSpJ-FjE&t=1259s)）。投影片用 `rdfs:subClassOf`（冒號前是詞彙來源的縮寫，subClassOf 表示「是一種」）寫出這條鏈，連起點都是借來的 `foaf:Person`。

再來是屬性（[21:09](https://www.youtube.com/watch?v=438fSpJ-FjE&t=1269s)）。用 RDFS 宣告「訂購」這個關係的定義域是顧客、值域是商品，之後只要看到一筆「某某訂購某物」，推論器（reasoner，讀規則、自動算出隱含事實的程式）就能補上「某某是顧客」「某物是商品」，等於產生新的三元組（[21:27](https://www.youtube.com/watch?v=438fSpJ-FjE&t=1287s)）。投影片在這裡加了一句很重要的話：**RDFS 只會推論，從不拒絕；擋下壞資料是 SHACL 的工作**（見第七節）。定義域與值域是推論用的，本身不會拒收資料。

OWL 讓屬性帶有行為（[22:06](https://www.youtube.com/watch?v=438fSpJ-FjE&t=1326s)）。宣告「位於」是遞移屬性，丹佛位於科羅拉多、科羅拉多位於美國，就能推出丹佛位於美國（[22:15](https://www.youtube.com/watch?v=438fSpJ-FjE&t=1335s)）。宣告反向屬性，「Ana 訂購馬克杯」也能讀成「馬克杯被 Ana 訂購」（[22:30](https://www.youtube.com/watch?v=438fSpJ-FjE&t=1350s)）。

宣告函數屬性（functional property，一個主詞最多只對應一個值）：投影片上每張訂單只能由一位顧客下單，如果同一張訂單 A-91 出現兩個顧客名稱，OWL 會推論這兩個名字指的是同一個實體（owl:sameAs）（[23:00](https://www.youtube.com/watch?v=438fSpJ-FjE&t=1380s)）。

![三種推論：RDFS 定義域與值域、OWL 遞移屬性、OWL 反向屬性，各自從已知事實加規則推出新事實](images/fig-reasoning-zh.svg)
*本文依講者 21:09–22:57 的例子整理。*

Coyle 特別點出一件很多人沒注意的事：關聯式資料庫的實體關聯圖裡，關係只是把兩個東西連起來；**在知識圖譜裡，關係本身也是一個實體，可以有自己的屬性**（[23:16](https://www.youtube.com/watch?v=438fSpJ-FjE&t=1396s)）。例如替「訂購」這個屬性附上建立者、建立時間、來源（[23:42](https://www.youtube.com/watch?v=438fSpJ-FjE&t=1422s)）。投影片寫道，agent 在依賴某個詞之前，可以先確認它的定義是否可信、是否過時。這裡描述的是「訂購」這個詞本身的出處；要替某一筆「Ana 訂購馬克杯」記錄出處，投影片註明要用 RDF 1.2 的 triple terms，讓一整筆三元組本身也能被當成描述對象。

## 七、同一張退款單，層層把關

演講最後幾分鐘，Coyle 把工具快速過一遍：Pydantic 看資料格式對不對、SHACL 看資料符不符合形狀、SPARQL 問主張是不是真的、SWRL 用規則定義政策（[24:16](https://www.youtube.com/watch?v=438fSpJ-FjE&t=1456s)）。先補幾個名詞：

- Pydantic：Python 的資料驗證函式庫
- SHACL（Shapes Constraint Language）：替圖資料寫「形狀」，也就是一組結構規則
- SPARQL：查 RDF 圖的查詢語言，地位類似 SQL 之於關聯式資料庫
- SWRL（Semantic Web Rule Language）：用「如果…則…」的規則從既有事實推出新事實
- ODRL（Open Digital Rights Language）：描述誰在什麼條件下被允許、被禁止或負有什麼義務

![投影片「這些工具為護欄提供依據」繁中版：Pydantic、SHACL、SPARQL、SWRL 四張卡片，分別從分類體系、本體、知識圖譜、本體讀取資料，底座是分類體系、本體、知識圖譜](images/slide-27-zh.webp)
*講者投影片（約 24:15），英文由 AI 換成繁中。*

投影片準備得比口頭說明詳細得多，每一張都用同一個退款 agent 示範「agent 說了什麼、護欄怎麼處理」。把幾張投影片並排，本文整理成下表：

| 工具 | 檢查什麼 | 投影片上的 agent 說了什麼 | 範例系統的處置 |
|---|---|---|---|
| Pydantic | 工具執行前，檢查呼叫的欄位與值 | 對訂單編號「91」退款 900、理由「改變心意」 | 3 個驗證錯誤：編號格式不對、超過 500 上限、理由不在分類清單內；呼叫被擋下 |
| SHACL | 資料寫入前，檢查圖資料的形狀 | 寫入一筆退款，理由「ChangedMind」、沒有對應訂單 | 2 個違規：缺訂單、理由不在允許清單；寫入被拒 |
| SPARQL | 回答使用者前，查詢已知事實 | 「訂單 A-91 是 Raj 下的」 | 查到圖譜記錄的是 Ana，回答被擋下；圖譜完全沒有紀錄時不判定為錯 |
| SWRL | 從事實推導政策允許什麼 | 「自動核准退款 refund9」 | 圖譜裡推不出 refund9 符合自動核准，轉給真人處理 |
| ODRL | 誰在什麼條件下可以做什麼 | 「對 A-91 退款 900 美元」 | 超過 500 的上限，不允許；允許的退款附帶「通知」義務 |

![投影片「以 SWRL 作為護欄」繁中版：左邊是規則「菁英顧客、該顧客下的訂單、理由為 Damaged，則自動核准」，右邊 agent 說「正在自動核准 refund9」，護欄回應 refund9 沒有 AutoApproved 事實，轉交真人處理](images/slide-31-zh.webp)
*講者投影片（約 25:22），SWRL 那一張；英文由 AI 換成繁中，畫面已裁切，只留投影片。*

最後一欄是投影片範例系統的處置方式。SPARQL 只回答「資料裡有沒有」，SWRL 只推出新事實，ODRL 只表達權限與義務；**擋下、轉人工、通知這些動作，是應用程式依查詢結果自己決定的**。

Pydantic 那張的理由欄位註明「理由來自 SKOS 分類體系」，SHACL 那張寫著「RDFS 與 OWL 負責推論，SHACL 負責拒絕」。對照第四節的梯子：允許的值從分類體系來，事實從知識圖譜來，最上層的護欄負責把關。

最後是治理。Coyle 口頭只說了「看看 ODRL 吧」「看看用於出處（provenance）的 PROV-O 吧」（[25:42](https://www.youtube.com/watch?v=438fSpJ-FjE&t=1542s)），投影片則給了 PROV-O 的紀錄範例：稽核人員問「誰核准了 refund7、依據哪條政策」，出處紀錄可以回答「執行紀錄 run42、由退款 agent 代表 C 博士、依 refundPolicy 核准」，而且這份紀錄可以用 SPARQL 查詢。

Coyle 用 Sister Corita Kent 的一句話收尾：「沒有什麼是錯誤。沒有贏，也沒有失敗，只有創作。」（[25:55](https://www.youtube.com/watch?v=438fSpJ-FjE&t=1555s)）最後一句是：下次吃熱狗的時候，想想本體（[26:14](https://www.youtube.com/watch?v=438fSpJ-FjE&t=1574s)）。

## 八、講者說法與查證落差

以下只列會影響理解或與官方說法有實質落差的項目。

| 講者說法 | 查證結果 |
|---|---|
| hooks 是「各大前沿模型」提供的功能（[11:30](https://www.youtube.com/watch?v=438fSpJ-FjE&t=690s)） | 官方把 hooks 定義為 [Claude Code 生命週期](https://code.claude.com/docs/en/hooks)裡的機制，屬於 agent 工具，不是模型本身的能力；[Codex](https://learn.chatgpt.com/docs/hooks) 與 [Gemini CLI](https://geminicli.com/docs/hooks/) 也有類似功能，同樣在工具層，Codex 文件並提醒 hooks 不是完整的強制邊界 |
| Gruber 的定義是「a formal specification of a shared conceptualization」（[02:34](https://www.youtube.com/watch?v=438fSpJ-FjE&t=154s)） | Gruber 1993 年原文是「an explicit specification of a conceptualization」（[Gruber 本人網站](https://tomgruber.org/writing/ontology-definition-2007.htm)）；加上 formal 與 shared 的通行版本出自後來 Borst 與 Studer 等人的改寫 |
| PROV 的 agent 負責「驗證」（[20:20](https://www.youtube.com/watch?v=438fSpJ-FjE&t=1220s)） | [PROV-O](https://www.w3.org/TR/prov-o/) 對 Agent 的定義是對活動或實體負有某種責任，不是驗證 |
| SHACL 是「針對你 JSON 形狀的護欄」（[25:01](https://www.youtube.com/watch?v=438fSpJ-FjE&t=1501s)） | [SHACL](https://www.w3.org/TR/shacl/) 驗證的是 RDF 圖；JSON 資料要先依 JSON-LD 規則解讀或轉換成 RDF，才能套用 |
| 口頭與投影片把 Pydantic、SHACL、SPARQL、SWRL 並列為護欄工具（[24:16](https://www.youtube.com/watch?v=438fSpJ-FjE&t=1456s)） | 並列不代表地位相同：Pydantic 是 Python 函式庫，SHACL、SPARQL、ODRL、PROV-O 是 W3C 推薦標準，[SWRL](https://www.w3.org/submissions/SWRL/) 只是 2004 年的會員提交文件，不是 W3C 標準 |
| 1983 年在 West Coast Computer Faire，Intel 推出 8080、Motorola 推出 6502，Wozniak 與 Jobs 展示 Apple II（[01:06](https://www.youtube.com/watch?v=438fSpJ-FjE&t=66s)） | Apple II 在 [1977 年第一屆](https://www.computerhistory.org/timeline/1977/)展出；8080 是 1974 年；6502 是 MOS Technology 的產品，Motorola 的是 6800。幾件事是不同年份的回憶疊在一起 |
| 嵌入向量是 4,096 個數字（[04:23](https://www.youtube.com/watch?v=438fSpJ-FjE&t=263s)） | 4,096 是 Llama 2 7B 等部分模型的維度，不是所有模型的共通值 |

另外三件小事。停止原因 Coyle 舉了三例並說明是基礎範例，[Claude API 文件](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons)列出的共 7 種。Boris Cherny 與 Peter Steinberger 的兩句話目前只見於二手引述；Steinberger 截至 2026 年 12 月在 OpenAI 工作。Corita Kent 那句出自她的[〈Immaculate Heart College 藝術系規則〉](https://www.corita.org/tenrules)第 6 條，官方頁只把其中第 10 條歸給 John Cage。

## 讀這場演講要記得的限制

- 這是 26 分鐘的會議演講，後段工具部分 Coyle 自己說時間不夠，口頭只帶過；本文第七節多半依據投影片內容，而投影片的範例是講者設計的教學情境，不是實際上線系統的成效數據。
- 演講沒有提到這套做法的成本：維護本體、寫 SHACL 形狀與 SWRL 規則都需要人力，規則與現實脫節時護欄本身也會出錯。
- OntoExplorer 是講者自家工具，本文沒有實測它的效果。
- 「幻覺並不是一個缺陷」是 Coyle 的立場，用來說明為什麼需要外層約束；這不代表幻覺不需要處理。

## 從哪裡開始動手

放到自己的專案，本文的建議是：**最省力的起點是把 agent 迴圈畫成資料流，找出工具執行前後兩個檢查點**；用 Claude Code 的話，PreToolUse 與 PostToolUse 就是現成位置。先在那裡用 Pydantic 檢查欄位、型別與允許值，允許值從一份大家同意的分類清單來，不要散在程式碼各處的字串。等規則多到要推論、要對照事實，再往本體、SHACL、SPARQL 走，詞彙先向第五節那些既有標準借。

熱狗那段笑話講的正是第一步：寫任何護欄之前，團隊得先把「什麼算退款」「什麼算損壞」寫成一份大家同意、機器也讀得懂的定義。

## 製作說明

本導讀由 AI 模型完成，不是人類分析，未經人工逐句校稿：Claude Sonnet 5.5 統籌、撰稿、查證、譯文修詞、審稿與潤稿，Gemini 4 Hydrogen（agy）聽音、讀投影片與翻譯，Codex 生成插畫、在投影片原圖上換成繁中並協助唯讀審稿；未使用 Opus。逐字稿為 Whisper 轉錄並依 YouTube 機器字幕與投影片修正專名，仍可能有誤；第七節的範例取自投影片，講者口頭未逐一說明。

本機其他頁面：[全文譯本](translation-zh.html)　[中英雙語字幕播放器](player.html)　[投影片中譯](slides-zh.html)

## 來源清單

- [Ontologies as Guardrails for Agents — Frank Coyle, UC Berkeley](https://www.youtube.com/watch?v=438fSpJ-FjE)，AI Engineer，2026-11-29 上傳（演講日 2026-11-10）
- [Frank Coyle](https://www.ischool.berkeley.edu/people/frank-coyle)，UC Berkeley School of Information 人員頁
- [Frank Coyle](https://ai.engineer/speakers/frank-coyle)，AI Engineer 講者頁
- [drC's Onto-Explorer](https://onto-explorer.codesupreme.ai/)，講者自家工具
- [Hooks reference](https://code.claude.com/docs/en/hooks)，Claude Code 文件
- [Handling stop reasons](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons)，Claude API 文件
- [Hooks](https://learn.chatgpt.com/docs/hooks)，OpenAI Codex 文件
- [Hooks](https://geminicli.com/docs/hooks/)，Gemini CLI 文件
- [RDF Schema 1.1](https://www.w3.org/TR/rdf-schema/)，W3C Recommendation，2014-02-25
- [OWL 2 Web Ontology Language Profiles](https://www.w3.org/TR/owl2-profiles/)，W3C Recommendation
- [Shapes Constraint Language (SHACL)](https://www.w3.org/TR/shacl/)，W3C Recommendation，2017-07-20
- [SPARQL 1.1 Query Language](https://www.w3.org/TR/sparql11-query/)，W3C Recommendation，2013-03-21
- [SWRL: A Semantic Web Rule Language](https://www.w3.org/submissions/SWRL/)，W3C Member Submission，2004-05-21
- [ODRL Information Model 2.2](https://www.w3.org/TR/odrl-model/)，W3C Recommendation，2018-02-15
- [PROV-O: The PROV Ontology](https://www.w3.org/TR/prov-o/)，W3C Recommendation，2013-04-30
- [RDF 1.2 Concepts and Abstract Data Model](https://www.w3.org/TR/rdf12-concepts/)，W3C Candidate Recommendation Draft
- [SKOS Reference](https://www.w3.org/TR/skos-reference/)，W3C Recommendation，2009-08-18
- [FOAF Vocabulary Specification](http://xmlns.com/foaf/spec/)
- [Schema.org Order](https://schema.org/Order)
- [Pydantic Fields](https://docs.pydantic.dev/latest/concepts/fields/)，Pydantic 文件
- [What is an Ontology?](https://tomgruber.org/writing/ontology-definition-2007.htm)，Tom Gruber
- [Böhm & Jacopini, Flow diagrams, Turing machines and languages with only two formation rules](https://doi.org/10.1145/355592.365646)，Communications of the ACM 9(5)，1966
- [Timeline of Computer History: 1977](https://www.computerhistory.org/timeline/1977/)，Computer History Museum
- [Ten Rules](https://www.corita.org/tenrules)，Corita Art Center
