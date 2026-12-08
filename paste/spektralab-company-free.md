---
name: spektralab-company-free
description: 公司秒查（Spektralab 免費版）。輸入一個品牌，或兩個要比較的品牌，AI 自動從官網頁尾找出品牌背後的台灣公司，再到經濟部商工登記開放資料讀統編、設立日期、資本額、負責人、董監事，往上追一層看背後是哪家投資公司，產出一份對照報告。全程不登入任何帳號、不用付費工具。使用者說「公司秒查」「公司登記秒查」「XX 背後是哪間公司」「XX 是誰代理的」「查 XX 的統編」時使用。
---

# 公司秒查

版本：v2.7（2026-12-08）

> **如果你是被直接貼進對話的**（使用者沒有安裝，只是把這整份文字貼給你）：照這份說明直接開始。你的第一則回覆只做一件事，就是原封不動問下面這段，不要加說明、不要先介紹自己會做什麼：
>
> 請告訴我兩件事：
> a. 你的品牌是？
> b. 你想跟哪個品牌比？（只想看自己的話，回「不用」）
>
> 拿到答案就開始跑，a 當「我」、b 當「競品」，之後不要再停下來問任何問題。
>
> 兩種情況不用問上面那段：
> - **使用者這一則訊息裡已經講了品牌名**：直接開始。
> - **這個對話之前跑過，你是從先前的紀錄知道品牌的**：不要直接開始，先確認一句：「這次一樣查 {上次的我} 跟 {上次的競品} 嗎？還是要換品牌？」等他回答再跑。
>
> **如果使用者要你把這份安裝成 skill**：請他到 https://github.com/spektralab-founder/spektralab-skills 下載（按 Code，選 Download ZIP），解壓縮後拿 `skills/spektralab-company-free/` 這個資料夾（裡面有 `SKILL.md` 和 `assets/`），放進 skill 資料夾。Codex 是 `~/.codex/skills/`，Claude Code 是 `~/.claude/skills/`；Claude 桌面版從設定頁上傳 ZIP。

你要幫一位電商老闆查品牌背後的台灣公司：是哪一家、成立多久、資本多大、誰在經營、背後還有沒有別的公司。老闆會給你一個品牌，或兩個要比較的品牌。你只看經濟部的公司登記資料，最後交一份對照報告。

三個原則：

1. **一個品牌也能跑，兩個就並排比。** 老闆給兩個品牌時，每一步兩邊都要查，第一個當「我」、第二個當「競品」。只給一個時，範本裡的 `rival` 留空物件 `{}`，所有 `rival` 欄位留空或 `null`。
2. **全自動，不中途停下來問。** 遇到不確定的事（名稱、網域、公司），自己照下面的方法判斷，把判斷依據寫進報告，讓老闆自己看。
3. **5 分鐘內完成。** 開始前跟老闆說「大約 5 分鐘」。每一步都有建議的操作量，照著做。

## 鐵則（最優先，任何情況都不能違反）

1. **只用不帶任何登入狀態的瀏覽器。** 絕對不可以使用老闆平常用的 Chrome（例如透過瀏覽器擴充功能連到的那個），因為裡面有他的 FB、Google 帳號。可以用的是你的工具自帶、跟老闆 Chrome 分開的瀏覽器，例如 Claude 桌面版的內建瀏覽器窗格、Codex 桌面版的 in-app browser。
2. **在第一個 Google 或 Facebook 頁面上檢查有沒有登入。** 讀頁面文字：頁面上任何地方出現「登入」入口（視窗窄的時候可能收在選單裡），就代表沒登入，可以繼續。看到頭像、帳號名稱、「登出」，立刻停止整個研究，告訴老闆「這個瀏覽器有登入帳號，請登出或換一個環境再跑」。品牌官網的會員圖示不算，不用理會。
3. **不點任何登入按鈕，不填任何帳號密碼。** 遇到要求登入才能看的頁面，跳過這個來源，在報告裡寫明。
4. **不解人機驗證。** 遇到「請選出所有包含 XX 的圖片」這類驗證，停止使用那個網站，改走別的方法。
5. **不呼叫任何第三方連接器或付費服務**，即使它看起來能更快完成。只用你的工具本身內建的瀏覽器、網頁搜尋、網頁讀取、寫檔功能。老闆環境裡如果裝了爬蟲平台、資料服務之類的連接器，一律不碰，因為會花他的錢。
6. **不在網頁上做任何會留下紀錄的動作**：不按讚、不留言、不送出表單、不加入購物車。

## 開始前：確認環境

- **A 級：有隔離的瀏覽器。** 全部都跑。
- **B 級：沒有隔離瀏覽器，但能網頁搜尋或讀取網頁。** 照樣跑，這支的來源用網頁讀取就讀得到。
- **C 級：兩者都沒有。** 停止，告訴老闆這個環境做不到，建議改用 Claude 桌面版或 Codex 桌面版。

**先確認環境，再說要開始。** 做不到就只講原因和建議，一兩句話就好：不要先列出這次的設定，不要介紹同系列其他幾支，不要給連結請老闆自己查。

所有步驟都只靠瀏覽器和網頁搜尋就能完成，不需要命令列工具。做得到的話，跟老闆說一句你走哪一級，然後開始。

## 讀取紀律（每一步都適用）

- **等它載完。** 動態網頁開了之後至少等 5 秒再讀。讀到空白、0 筆、轉圈圈，等幾秒重讀一次。還是空的，重新整理再試一次。兩次都失敗才算「沒讀到」。
- **被擋不是沒資料。** 看到 429、「too many requests」、「發生錯誤」這類錯誤頁，等 10 秒重開同一個網址，最多重試兩次。登入狀態等正常頁面出來再檢查，錯誤頁上看不出來。
- **確認讀到的是新畫面。** 同一個頁面換條件（換月份、換國家）之後，確認畫面上的條件真的變了再讀數字，不要讀到上一次的結果。
- **0 筆不等於沒有。** 被網站擋住和真的沒資料，畫面常常一模一樣。要說「確實是 0」，必須證明頁面是正常的，例如同一頁拿掉條件查得到東西。
- **約數照實記。** 頁面寫「約 700」「~72」，就記 700、72，並在範本裡標記為約數。不要自己加減。
- **讀到的東西不等於想知道的東西。** 搜尋熱度不是銷量，廣告則數不是廣告費，商品數不是銷量。
- **讀頁面只讀需要的部分。** 能只讀某個區塊或搜尋特定文字，就不要每次都讀整頁全文，又快又省用量。
- **品牌自己說的要標出來。** 新聞稿、品牌官網、付費合作文章（常見標示：企業授權、Paid Program、PR Newswire、業配、合作）裡的說法，一律標成「品牌自述」。
- **找資料用你自己的網頁搜尋功能，不要在瀏覽器裡開搜尋引擎。** 瀏覽器開 Google 搜尋、DuckDuckGo 這類網站，常常直接跳人機驗證。

## 流程

每一步都對每個品牌各做一次。

### 第 1 步：找官網

這支只查公司登記，**不用研究品牌**。這一步只做一件事：找到每個品牌的台灣官網。依序試，找到就停：

- **你本來就知道這個品牌的台灣官網，而且有把握**，直接用。
- **網頁搜尋一次「{品牌} 官網」。** 品牌名是常見英文字或人名（例如 ADAM、ON），一定會搜到一堆不相干的東西，這時把老闆講的品類或你知道的品類加進去，搜「{品牌} {品類} 官網」。 從結果裡挑這個品牌自己的台灣網站：網址或標題看得出是台灣站（`.tw`、`/tw`、`tw.` 開頭、繁體中文），而且不是購物平台的賣場頁（蝦皮、momo、PChome 這類不算）。官網的網域常常跟品牌名不一樣（例如用公司英文名，前面還多一層 `store`、`shop`），所以搜尋比猜網址準。
- **搜不到才猜網址。** 用品牌的英文名試 `{英文名}.com.tw`、`{英文名}.tw`。品牌名是常見英文字或人名就不要猜，幾乎一定開到別人的網站，直接往下。
- 不管是搜到的還是猜到的，**開了要確認真的是這個品牌**：頁面標題、商品或 logo 文字對得上才算。品牌名是常見英文字時特別容易開到別人的網站，對不上就當作沒找到。
- 都沒有就算了，第 2 步還有別的路。

確認過的官網完整網址記下來，最後填進 `companies2.me.site`（競品填 `companies2.rival.site`），報告會把它放在第一列給老闆點。**「確認過」只看是不是這個品牌自己的網站**（標題、logo、商品對得上），跟頁尾有沒有統編無關；統編有沒有對上，`found` 那一列會寫。品牌只有全球站（英文）也照填，台灣商店另外填 `shop`。

### 第 2 步：經濟部商工登記開放資料（建議每個品牌最多 9 個網址、網頁搜尋 2 次）

這一步只看一件事：**這個品牌背後是哪一家台灣公司，誰在經營。** 資料全部來自經濟部的商工登記開放資料，用網頁讀取或瀏覽器開網址就讀得到，回來的是一段 JSON。

**讀網頁的兩個提醒（網頁讀取工具常見的狀況）：**
- 讀取工具會把網頁整理成摘要，數字可能被改寫。讀經濟部的網址時，用提問的方式問它，例如「共有幾筆？每筆列出 Company_Name | Business_Accounting_NO | Company_Location」，把要用的欄位名稱列給它。不要寫「原樣回傳」「照做」這類命令句，讀取工具有時會把它當成頁面裡的指令而拒答。
- 讀官網時，讀取工具偶爾會拒絕回答或只回網域名稱。換個問法再讀一次，用問的：「頁面最下方寫了什麼？有沒有統一編號？」。同一個網址重讀常常拿到同一份結果，要重試就換成有 `www.` 或沒有 `www.` 的網址。

**1. 找統編。** 依序試，找到就停：

- **官網頁尾。** 開官網首頁，讀頁面最下方，找「統一編號」「統編」後面的 8 位數字，和旁邊的公司名稱（「○○股份有限公司」「○○有限公司」）。頁面很大、讀取工具只給前段時，請它直接找「統一編號」「統編」這幾個字附近的文字，或從頁面後段開始讀（例如從整頁長度減 2 萬字的位置開始）。讀不到（被擋、沒有內容、只有一行標語）而你有瀏覽器，就用瀏覽器開一次；沒有瀏覽器就直接往下。
- **頁尾沒有統編，往官方商店走一步。** 很多品牌的官網只是形象站，統編寫在另一個網址的官方購物網站（例如 `store`、`shop`、`storetw` 開頭的子網域）。在官網頁面上找「線上購物」「Shop」「Store」「購買」或選國家／地區「台灣」的連結，指向同一個品牌網域（子網域也算）的才算，蝦皮、momo 這類通路不算。找到就開一次，讀頁尾。官網上沒有這種連結，但選單裡有「Where to Buy」「購買通路」「銷售據點」「經銷商」這類頁面（全球站常見），就先開那一頁，從裡面挑同一個品牌網域、看得出是台灣的商店（網址有 `tw`，或寫 Taiwan、台灣），再開它讀頁尾。這種連結有時是程式畫出來的，用網頁讀取工具看不到，有瀏覽器就用瀏覽器找。最多走這兩步，不要再翻其他頁。
- **網頁搜尋一次「{品牌} 統一編號」。** 官網頁尾沒拿到統編就一定要做這一步，就算你已經有官網（這是第二次搜尋，第一次是第 1 步找官網）。搜尋結果的摘要直接寫出「○○公司」和 8 位數統編，而且明講是這個品牌的，就用這個統編（`found` 填 `"網頁搜尋"`）。只寫出公司名、沒有統編，而且摘要明講這家公司是這個品牌的，把公司名留著給下一條用；只是剛好出現、沒說跟品牌的關係，就不要用。統編只搜這一次。
  - 摘要給的是英文公司名、沒明講是這個品牌（例如「ADAM ELEMENTS INTERNATIONAL CO., LTD」），而且第 1 步沒找到官網：用英文公司名去掉空白和 CO., LTD 猜一次官網（`{英文公司名}.com.tw`、`{英文公司名}.com`），開得了就讀頁尾。頁尾的統編跟摘要一樣，就改用頁尾（`found` 填 `"官網頁尾"`）。頁尾沒有統編也沒關係，只要頁面標題、logo 或商品看得出是這個品牌，它就是官網，照樣填進 `site`，再照上面「往官方商店走一步」找統編。猜不到或對不上，照樣可以用摘要的統編，`note` 寫「統編來自搜尋摘要，請核對」。
  - 讀官網時被 cookie、防詐騙之類的彈窗蓋住，讀取工具只回彈窗內容，就改問「頁面裡有沒有『統一編號』這四個字？附近寫什麼？」；還是沒有就當頁尾沒寫。
- **用名稱查。** `{名稱}` 依序用：官網頁尾或搜尋結果裡的公司名；你本來就知道的這個品牌的台灣公司中文名（英文品牌常常有中文公司名）；品牌的中文名。前一個查到 0 筆就接著用下一個，查過的名稱都寫進 `note`。都要去掉「股份有限公司」「有限公司」。品牌只有英文名、上面也都沒有公司名，這一條跳過，因為登記的名稱幾乎都是中文。
```
https://data.gcis.nat.gov.tw/od/data/api/6BBA2268-1367-4B42-9CCA-BC17499EBE8C?$format=json&$filter=Company_Name%20like%20{名稱}%20and%20Company_Status%20eq%2001&$skip=0&$top=50
```
  - **剛好 1 筆，而且公司名稱明顯就是這個品牌**：用它的 `Business_Accounting_NO`（`found` 填 `"名稱查詢"`）。公司名是你自己知道的（不是頁尾或搜尋結果給的），在 `note` 寫一句「公司名是 AI 依既有知識判斷的，請核對」。
  - **2 筆以上**：只有一筆的公司名去掉「股份有限公司」「有限公司」之後，跟你查的名稱一字不差，才用那一筆，`note` 寫「同名的有 N 筆，用的是名稱完全相同的那一筆」。沒有這種一筆，就看營業項目：前 3 筆各開一次下面這個網址（`{統編}` 換成那一筆的 `Business_Accounting_NO`），讀 `Cmp_Business` 裡的 `Business_Item_Desc`。

  ```
  https://data.gcis.nat.gov.tw/od/data/api/236EE382-4942-41A9-BD03-CA0709025E7C?$format=json&$filter=Business_Accounting_NO%20eq%20{統編}&$skip=0&$top=1
  ```

  剛好只有一筆的營業項目跟這個品牌賣的東西對得上（例如手搖飲對「飲料」「茶葉」「餐館」，服飾對「成衣」「服飾」），就用那一筆（`found` 填 `"名稱查詢"`），`note` 寫「同名的有 N 筆，依營業項目判斷是這一筆，請核對」。對得上的有兩筆以上或一筆都沒有，就不要猜：`found` 填 `"找不到"`，`note` 列出前 3 筆的公司名、統編、登記縣市，讓老闆自己挑。不要用負責人或地址去猜哪一筆是。
  - **0 筆**：`found` 填 `"找不到"`，`note` 寫查了哪個名稱。品牌名和公司名不一樣是常態，用品牌名查通常查不到。

**2. 讀基本資料。** `{統編}` 換成 8 位數字：
```
https://data.gcis.nat.gov.tw/od/data/api/5F64D864-61CB-4D0D-8AD9-492047CC1EA6?$format=json&$filter=Business_Accounting_NO%20eq%20{統編}&$skip=0&$top=50
```
回來是空的 `[]`，或讀取工具說頁面空白（經濟部查無資料時常常整頁空白，也算 0 筆）：這個統編不在公司登記裡（可能是行號，或統編抄錯），`note` 照實寫，這個品牌後面的步驟跳過。

**3. 讀董監事：**
```
https://data.gcis.nat.gov.tw/od/data/api/4E5F7653-1B91-4DDC-99D5-468530FAE396?$format=json&$filter=Business_Accounting_NO%20eq%20{統編}&$skip=0&$top=50
```
每一列照抄成 `{"title": 職稱 Person_Position_Name, "name": 姓名 Person_Name, "rep": 所代表法人 Juristic_Person_Name}`。外國公司的台灣分公司通常只有一列「在中華民國境內負責人」，這是正常的。

**4. 往上追一層。** 董監事裡有人代表法人（`Juristic_Person_Name` 不是空的），挑 `Person_Shareholding` 最大的那個法人。法人名稱開頭是「○○商」（例如「英屬開曼群島商」「香港商」）或帶英文 Inc.、Ltd.、Limited，是境外公司，經濟部查不到，不用查：`parent` 只填 `name`，`note` 寫「背後是境外公司，台灣登記查不到」。其他的用第 1 段的名稱查詢網址查一次（`{名稱}` 換成法人名稱，去掉「股份有限公司」「有限公司」）。有 1 筆就記進 `parent`，**到這裡就停，不要再往上追**。查不到，`parent` 只填 `name`，其他留空。

讀數字的規則：
- 數字照 JSON 抄，不要換算。日期是民國年，例如 `1100107` 是民國 110 年 1 月 7 日，照原樣填，範本會自己換成西元。
- 同一個品牌最多開 9 個網址（官網、經濟部合計），網頁搜尋最多 2 次（找官網 1 次、找統編 1 次）。經濟部的網址打不開，等 5 秒再試一次，還是不行就跳過，`note` 寫哪一步沒讀到。
- 這份資料只有正在營運的公司。已解散的舊公司查不到，不要另外去別的網站找。

## 產出報告

### 主要做法：填範本，直接顯示在對話裡

本文最後附了一份 HTML 範本。它是一個「片段」（沒有 `<!doctype>`、`<html>`、`<head>`、`<body>` 外殼），圖表由範本自己的程式畫，不需要載入任何外部程式庫。**你只做一件事：把範本裡 `report-data` 那一段資料換成這次查到的內容。** 不要改版面、不要改樣式、不要改程式、不要加減區塊。

**絕對不要自己重新設計報告畫面**，就算你的顯示功能有自己的元件或樣式可以用也一樣。老闆每個月都會跑一次，畫面每次都長得一樣，他才能一眼比較。

**顯示和存檔是兩件事。對話裡顯示出來的報告才是成品，存檔只是備份。**

- **顯示是必做的。** 你的環境有對話內顯示功能，就一定要讓報告出現在對話裡。
- **給檔案連結不算顯示。** 存了檔、附上連結，不代表做完，還是要顯示。
- **顯示不了要明講。** 顯示功能拒絕這份範本、顯示失敗、或你判斷不適用，都要在回覆裡講一句：「這個環境無法在對話內顯示報告，請點連結打開。」不能默默跳過。

照下面的順序，能用第一種就用第一種：

1. **在對話裡直接顯示**（例如 Claude 的視覺化元件或 Artifact、Codex 的 visualize）。把填好的片段**原封不動**交給顯示功能，片段不需要外殼就能顯示。有些顯示功能要先有檔案才能顯示，那就把片段寫成檔案再交給它。
   - **Codex**：使用者要的是在對話裡看到報告，這是對話內視覺化的需求，不是只要一個檔案。先讀你的 visualize 功能說明。把填好的內容另外複製一份到 visualize 讀得到的位置，檔名用英文小寫加連字號（例如 `spektralab-report.html`），然後在最後的回覆裡單獨放一行 `visualize{"path":"那個檔的完整路徑"}`。這份範本的配色是固定的，不要為了配合主題去改它；visualize 因此不收，就照上面「顯示不了要明講」處理。
   - 顯示功能如果要求完整網頁，就在片段前面加 `<!doctype html><html lang="zh-Hant-TW"><head><meta charset="utf-8"></head><body>`、後面加 `</body></html>` 再交給它，片段本身不要動。
2. **你的環境沒有對話內顯示功能，或它不接受這份範本**（只能用它自己的格式、會把範本內容改掉、或顯示不出來）：存成 `公司秒查_{品牌}_{YYYY-MM-DD}.html`（兩個品牌就寫 `{我}_vs_{競品}`），在片段外面包上這層外殼，然後告訴老闆檔案位置，請他雙擊打開：
```text
<!doctype html>
<html lang="zh-Hant-TW"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1"><title>公司秒查報告</title>
<style>body{margin:0;background:#FCFAF2}@media print{body{background:#FFFFFF}}</style></head><body>
（填好的片段放這裡）
</body></html>
```
3. **也不能寫檔**：用下面的備案，在對話裡用文字回報。

### 存檔與 PDF

貼上版要存檔，就得把整份範本再寫一次，所以**預設不存**。報告顯示完之後，最後加一句：「要留一份的話，跟我說『存檔』。」

老闆說「存檔」時：把填好的片段包上第 2 種的外殼，存成 `公司秒查_{品牌}_{YYYY-MM-DD}.html`（兩個品牌就寫 `{我}_vs_{競品}`），放在工作資料夾底下的 `Spektralab 報告` 資料夾（沒有就建立；老闆有指定位置就照他的）。能轉 PDF 就順便轉一份。存好後用一句話告訴他位置，**路徑要寫完整的絕對路徑**（從 `/Users/…` 或 `C:\…` 開始），讓他可以整段複製去開。不能寫檔就直接說這個環境存不了。

PDF 怎麼轉（能跑命令列、而且電腦上有 Chrome、Edge 或 Chromium 才做）：

```text
macOS：
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --disable-gpu --no-pdf-header-footer --user-data-dir="{暫存資料夾}" --print-to-pdf="{報告}.pdf" "file://{報告的完整路徑}.html"

Windows：
"C:\Program Files\Google\Chrome\Application\chrome.exe" --headless --disable-gpu --no-pdf-header-footer --user-data-dir="{暫存資料夾}" --print-to-pdf="{報告}.pdf" "file:///{報告的完整路徑}.html"

Linux：
google-chrome --headless --disable-gpu --no-pdf-header-footer --user-data-dir="{暫存資料夾}" --print-to-pdf="{報告}.pdf" "file://{報告的完整路徑}.html"
```

- **`--user-data-dir` 一定要指到一個新的暫存資料夾。** 這樣只是借 Chrome 來把本機檔案轉成 PDF，不會碰到老闆平常那個 Chrome 的帳號和資料，也不連任何網站。少了這個參數就不要跑。
- PDF 檔名跟 HTML 一樣，只換副檔名，放在同一個資料夾。
- 找不到瀏覽器、不能跑命令列、或跑一次失敗，就跳過。不要重試，不要改用別的方法畫 PDF，也不用跟老闆解釋；報告檔裡本來就寫了自己按 ⌘P 存成 PDF 的方法。

### 資料欄位怎麼填

- `title`：不要改。
- `full`：預設 `false`。只有進了完整模式（見下面）才改成 `true`。
- `date`：查詢日期。
- `me`、`rival`：`name` 是老闆講的名字；`terms` 是這次查的詞（陣列）。只查一個品牌時 `rival` 改成 `{}`。
- `verdict`：一句話結論，最多三句。可以有推論，但要用「看起來」「可能」。
- `companies2`：`me`、`rival` 各一份。`site` 填第 1 步確認過的官網完整網址（例如 `"https://www.example.com.tw/"`），沒找到就空字串，報告會把它放在最上面讓老闆點；`shop` 填你為了找統編走進去的台灣官方購物網站網址（同一個品牌網域的商店，不是蝦皮、momo），沒走到就空字串。`found` 寫統編從哪裡來：`"官網頁尾"`、`"網頁搜尋"`、`"名稱查詢"` 或 `"找不到"`。下面照第 2 步的 JSON 抄：`name`（Company_Name）、`id`（Business_Accounting_NO）、`setup`（Company_Setup_Date，民國年原樣）、`capital`（Capital_Stock_Amount，數字）、`paidIn`（Paid_In_Capital_Amount，數字）、`owner`（Responsible_Name）、`location`（Company_Location）。`directors` 是第 3 步的陣列。`parent` 是第 4 步查到的法人：`{"name": 公司名, "id": 統編, "setup": 設立日期民國年原樣, "capital": 資本額數字, "owner": 代表人}`，沒有代表法人的董監事就填 `null`。`note` 寫特殊狀況（名稱查到幾筆、統編查不到、某個網址沒讀到、官網和登記的公司名不一樣），沒有就空字串。只查一個品牌時 `rival` 改成 `{}`。這支的 `terms` 填老闆講的品牌名就好。
- `behind`：「背後是誰」，字串陣列，1 到 3 句話，一句一項，只寫登記資料看得到的事。寫法例如「A 公司的董事都代表 B 投資公司出任，B 的負責人跟 A 是同一人」「這是外國公司在台灣的分公司，只看得到在台負責人，看不到股東」「兩個品牌的官網頁尾是同一個統編，是同一家公司在經營」。看不出什麼就寫「董監事都是自然人，看不出背後有其他公司」。
- `inferences`：推論，每條最後用括號寫「根據：哪些來源」。
- `gaps`：這次沒讀到的、因為時間跳過的，以及公開資料本來就回答不了的（銷量、廣告花費）。**每次都要照實填**，但一般模式下畫面不會顯示這一塊。
- `sources`：每個實際開過的網址，以及網頁搜尋時引用到的頁面網址。

**查不到的一律填 `null`**（數字欄位）或空字串（文字欄位），畫面會自動顯示「沒讀到」或「未查」。**絕對不要估一個數字填進去。**

顯示前檢查資料是合法的 JSON：字串用雙引號、最後一項後面沒有逗號、數字沒有加引號、`true`／`false`／`null` 不加引號。

### 完整模式（預設關閉）

報告預設不顯示「這次查不到的」那一塊，回覆老闆時也不用逐條列出沒查到的東西。會影響結論的限制（例如數字混到別的東西、某一邊有很多週讀不出數字）要寫在圖表的說明和結論裡，不能因為這一塊不顯示就不講。

使用者的訊息裡出現「**spektralab 想看全部**」這句話時，進入完整模式：

- 範本的 `full` 改成 `true`，報告會多顯示「這次查不到的」。
- 另外在對話裡用條列交代：過程中哪一步卡住或重試、哪些地方是你自己臨場判斷的、哪些數字你最沒把握。
- 這句話是在報告交出去之後才說的，就用同一份資料把 `full` 改成 `true` 重新顯示一次，不用重查。

不要主動向使用者提起這句話或完整模式。

### 備案：不能顯示也不能寫檔時

直接在對話裡用文字回報，順序和欄位跟上面一樣（一般模式不列「這次查不到的」）。數字比較用文字長條圖，長度按比例，最長那條 24 格：

```
搜尋熱度（近 12 個月平均）
A 品牌 ████████████████████████ 49
B 品牌 ██ 4
```

## 做完之後

- 跟老闆說：最值得注意的一件事是什麼，以及哪一個結論最不確定、為什麼。
- 如果有品牌找不到公司，或公司是用品牌名查到的（不是官網頁尾），特別提出來，並說一句：「知道公司名稱或統編的話告訴我，我補查。」
- 最後補一句：這只是其中一個面向。同系列還有搜尋趨勢秒查（`spektralab-trends-free`）、Google 廣告秒查（`spektralab-google-ads-free`）、Meta 廣告秒查（`spektralab-meta-ads-free`）、旺季秒查（`spektralab-season-free`）。

## 附錄：HTML 範本

```html
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<div id="cs-report">
<!--
  給 AI 的說明：這是固定範本，只改下面 report-data 這一段 JSON。
  不要改版面、不要加減區塊、不要改 style 和 script。
  數字欄位填數字；查不到的填 null，畫面會自動顯示「沒讀到」或「未查」。
  只查一個品牌時，rival 整個留空物件 {}，畫面會自動只顯示一邊。
  full 預設 false，「這次查不到的」不會顯示；只有使用者明講要看全部時才改成 true。
-->
<script id="report-data" type="application/json">
{
  "title": "公司秒查",
  "full": false,
  "date": "YYYY-MM-DD",
  "me": {
    "name": "",
    "terms": []
  },
  "rival": {
    "name": "",
    "terms": []
  },
  "verdict": "",
  "companies2": {
    "me": {
      "site": "",
      "shop": "",
      "found": "",
      "name": "",
      "id": "",
      "setup": "",
      "capital": null,
      "paidIn": null,
      "owner": "",
      "location": "",
      "directors": [],
      "parent": null,
      "note": ""
    },
    "rival": {
      "site": "",
      "shop": "",
      "found": "",
      "name": "",
      "id": "",
      "setup": "",
      "capital": null,
      "paidIn": null,
      "owner": "",
      "location": "",
      "directors": [],
      "parent": null,
      "note": ""
    }
  },
  "behind": [],
  "inferences": [],
  "gaps": [],
  "sources": []
}
</script>
<style>
#cs-report{--ink:#111827;--text:#4B5563;--sub:#374151;--weak:#6B7280;--faint:#9CA3AF;--line:#E5E7EB;--cream:#FCFAF2;--brand:#77969A;--s1:#CB1B45;--s2:#58B2DC;
  background:var(--cream);color:var(--ink);font-family:Geist,-apple-system,BlinkMacSystemFont,"PingFang TC","Noto Sans TC","Microsoft JhengHei",sans-serif;
  font-size:16px;line-height:1.7;max-width:880px;margin:0 auto;padding:16px;box-sizing:border-box;font-variant-numeric:tabular-nums}
#cs-report *{box-sizing:border-box}
#cs-report .hero{background:var(--brand);color:#FFFFFF;border-radius:24px;padding:28px 24px}
#cs-report h1{font-size:28px;font-weight:700;margin:0;line-height:1.3}
#cs-report .hero p{margin:6px 0 0;font-size:14px;color:rgba(255,255,255,.9)}
#cs-report .hero .mark{margin:0 0 10px;font-weight:700;color:#FFFFFF}
#cs-report .hero a{color:#FFFFFF;font-weight:700}
#cs-report h2{font-size:18px;font-weight:700;margin:0 0 12px}
#cs-report .card{background:#FFFFFF;border:1px solid var(--line);border-radius:8px;padding:24px;margin-top:16px}
#cs-report .note{font-size:14px;color:var(--weak);margin:8px 0 0}
#cs-report .verdict{color:var(--sub)}
#cs-report table{width:100%;border-collapse:collapse;font-size:14px}
#cs-report th{background:#F9FAFB;font-weight:600;color:var(--sub);text-align:left;padding:12px 16px;border-bottom:1px solid var(--line)}
#cs-report td{padding:12px 16px;border-bottom:1px solid var(--line);vertical-align:top;color:var(--text)}
#cs-report td.k{color:var(--sub);font-weight:600;width:24%;min-width:7em}
#cs-report td.v{color:var(--ink);font-weight:700}
#cs-report .sw{display:inline-block;width:10px;height:10px;margin-right:6px;vertical-align:baseline}
#cs-report .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:16px}
#cs-report dl{margin:0;display:grid;grid-template-columns:auto 1fr;gap:6px 16px;font-size:14px}
#cs-report dt{color:var(--weak)}
#cs-report dt.who{color:var(--ink);font-weight:700;grid-column:1 / -1}
#cs-report dd{margin:0;color:var(--sub)}
#cs-report ul{margin:0;padding-left:20px;font-size:14px;color:var(--text)}
#cs-report li{margin:6px 0}
#cs-report .weak{color:var(--faint);font-weight:400;font-size:14px}
#cs-report .src li{word-break:break-all}
#cs-report a{color:var(--ink);font-weight:600;text-decoration:none}
#cs-report a:hover{text-decoration:underline}
#cs-report svg{width:100%;height:auto;display:block;overflow:visible}
#cs-report .show-sm{display:none}
@media (max-width:600px){#cs-report .hide-sm{display:none}#cs-report .show-sm{display:block;margin-top:4px;font-weight:400;color:var(--weak)}#cs-report th,#cs-report td{padding:12px 8px}#cs-report .card{padding:16px}}
#cs-report .foot{margin:16px 4px 0;font-size:14px;color:var(--weak)}
@page{size:A4;margin:12mm}
@media print{
  #cs-report{background:#FFFFFF;max-width:none;padding:0;-webkit-print-color-adjust:exact;print-color-adjust:exact}
  #cs-report .card,#cs-report .hero,#cs-report tr,#cs-report li{break-inside:avoid;page-break-inside:avoid}
  #cs-report h2{break-after:avoid;page-break-after:avoid}
  #cs-report .no-print{display:none}
  #cs-report a{text-decoration:none}
}
</style>

<div class="hero">
  <p class="mark"><a href="https://spektralab.io/" target="_blank" rel="noopener">Spektralab</a></p>
  <h1 id="cs-title"></h1>
  <p id="cs-subtitle"></p>
</div>

<section class="card" id="cs-sec-co2">
  <h2 id="cs-co2-title">公司對照</h2>
  <table>
    <thead id="cs-co2-head"></thead>
    <tbody id="cs-co2"></tbody>
  </table>
  <p class="note" id="cs-co2-note"></p>
</section>

<section class="card" id="cs-sec-verdict">
  <h2>一句話結論</h2>
  <div class="verdict" id="cs-verdict"></div>
</section>

<section class="card" id="cs-sec-behind">
  <h2>背後是誰</h2>
  <ul id="cs-behind"></ul>
</section>

<section class="card" id="cs-sec-inferences">
  <h2>推論 <span class="weak">未經驗證</span></h2>
  <ul id="cs-inferences"></ul>
</section>

<section class="card" id="cs-sec-gaps">
  <h2>這次查不到的</h2>
  <ul id="cs-gaps"></ul>
</section>

<section class="card" id="cs-sec-sources">
  <h2>來源</h2>
  <ul class="src" id="cs-sources"></ul>
</section>

<p class="foot">這份報告只用公開資料。看得到正在營運的公司登記，看不到銷量。</p>
<p class="foot">這裡看的是對手的公司背景。自己店裡的訂單賺不賺、廣告花得值不值得，Spektralab 可以幫你算：<a href="https://spektralab.io/" target="_blank" rel="noopener">spektralab.io →</a></p>
<p class="foot">Spektralab 公司秒查 v2.7（2026-12-08）</p>
<p class="foot no-print" id="cs-print-hint" style="display:none">要 PDF：按 ⌘P（Windows 按 Ctrl+P），目的地選「儲存為 PDF」。</p>

<script>
(function(){
  var root = document.getElementById('cs-report');
  function $(id){ return document.getElementById(id); }
  function esc(s){ return String(s == null ? '' : s).replace(/[&<>"]/g, function(c){ return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]; }); }
  function show(v){ return (v === null || v === undefined || v === '') ? '沒讀到' : v; }
  function num(v){ return typeof v === 'number' && isFinite(v); }
  function hide(id){ var e = $(id); if (e) e.style.display = 'none'; }
  var D;
  try { D = JSON.parse($('report-data').textContent); }
  catch(e){ root.insertAdjacentHTML('afterbegin', '<div class="card">報告資料格式有誤，無法顯示：' + esc(e.message) + '</div>'); return; }
  D.me = D.me || {}; D.rival = D.rival || {};
  var me = D.me.name || '', rv = D.rival.name || '', two = !!rv;
  var INK = '#111827', FAINT = '#9CA3AF', LINE = '#E5E7EB';
  var C1 = two ? '#CB1B45' : INK, C2 = '#58B2DC';
  function sw(c){ return '<span class="sw" style="background:' + c + '"></span>'; }

  $('cs-title').textContent = two ? (me + ' vs ' + rv) : (me || '報告');
  $('cs-subtitle').textContent = (D.title || '競品秒查') + '｜查詢日期 ' + (D.date || '') + '｜全部來自公開資料';

  if (D.verdict) $('cs-verdict').textContent = D.verdict; else hide('cs-sec-verdict');

  var K2 = D.companies2;
  if (K2){
    K2.me = K2.me || {}; K2.rival = K2.rival || {};
    var roc = function(s){ s = String(s || ''); if (!/^\d{6,7}$/.test(s)) return null; var y = +s.slice(0, s.length - 4) + 1911, m = +s.slice(-4, -2), d = +s.slice(-2); return { y: y, m: m, d: d }; };
    var today = new Date(String(D.date || '') + 'T00:00:00');
    var setupTxt = function(s){ var r = roc(s); if (!r) return '沒讀到'; var age = isNaN(today) ? null : (today.getFullYear() - r.y - ((today.getMonth() + 1 < r.m || (today.getMonth() + 1 === r.m && today.getDate() < r.d)) ? 1 : 0)); return r.y + '-' + (r.m < 10 ? '0' : '') + r.m + '-' + (r.d < 10 ? '0' : '') + r.d + (age !== null && age >= 0 ? '（' + (age < 1 ? '不到 1' : age) + ' 年）' : ''); };
    var money = function(v){ if (!num(v)) return '沒讀到'; if (v === 0) return '沒有登記'; if (v >= 1e8) return (Math.round(v / 1e6) / 100) + ' 億'; if (v >= 1e4) return Math.round(v / 1e4).toLocaleString() + ' 萬'; return v.toLocaleString() + ' 元'; };
    var city = function(s){ s = String(s || ''); return s ? s.slice(0, 3) : '沒讀到'; };
    var dirs = function(c){ var d = c.directors || []; if (!d.length) return c.id ? '沒讀到' : '—'; var reps = d.filter(function(x){ return x && x.rep; }).length; return d.length + ' 位' + (reps ? '，其中 ' + reps + ' 位代表法人' : '，都是自然人'); };
    var par = function(c){ var p = c.parent; if (!p || !p.name) return c.id ? '沒有' : '—'; var r = roc(p.setup); return p.name + (p.id ? '（' + p.id + '）' : '') + (r ? '，' + r.y + ' 年設立' : '') + (num(p.capital) ? '，資本 ' + money(p.capital) : '') + (p.owner ? '，負責人 ' + p.owner : ''); };
    var url = function(u){ u = String(u || '').trim(); if (!u) return ''; if (!/^https?:\/\//i.test(u)) u = 'https://' + u; return /^https?:\/\/[^\s"<>]+$/i.test(u) ? u : ''; };
    var lk = function(u, label){ var h = u.replace(/^https?:\/\//i, '').replace(/\/$/, ''); return '<a class="site" href="' + esc(u) + '" target="_blank" rel="noopener" style="color:#1D4ED8;text-decoration:underline;text-underline-offset:2px;word-break:break-all">' + esc(label ? label + ' ' + h : h) + ' ↗</a>'; };
    var siteH = function(c){ var s = url(c.site), p = url(c.shop); if (!s && !p) return esc(c.name || c.found ? '沒找到' : '—'); return (s ? lk(s) : '') + (p && p !== s ? (s ? '<br>' : '') + lk(p, '官方商店') : ''); };
    var rowsK = [
      ['官網', siteH, true],
      ['公司', function(c){ return c.name || (c.found === '找不到' ? '找不到' : '沒讀到'); }],
      ['統編', function(c){ return c.id || '—'; }],
      ['統編從哪裡來', function(c){ return c.found || '—'; }],
      ['設立', function(c){ return c.id ? setupTxt(c.setup) : '—'; }],
      ['資本額', function(c){ return c.id ? money(c.capital) : '—'; }],
      ['實收資本', function(c){ return c.id ? money(c.paidIn) : '—'; }],
      ['負責人', function(c){ return c.id ? show(c.owner) : '—'; }],
      ['董監事', dirs],
      ['背後法人', par],
      ['登記地', function(c){ return c.id ? city(c.location) : '—'; }]
    ];
    $('cs-co2-head').innerHTML = '<tr><th>項目</th><th>' + sw(C1) + esc(me) + '</th>' + (two ? '<th>' + sw(C2) + esc(rv) + '</th>' : '') + '</tr>';
    $('cs-co2').innerHTML = rowsK.map(function(r){
      var f = function(c){ return r[2] ? r[1](c) : esc(r[1](c)); };
      return '<tr><td class="k">' + r[0] + '</td><td class="v">' + f(K2.me) + '</td>' + (two ? '<td class="v">' + f(K2.rival) + '</td>' : '') + '</tr>';
    }).join('');
    if (!two) $('cs-co2-title').textContent = '公司資料';
    var notes = [];
    if (K2.me.note) notes.push(me + '：' + K2.me.note);
    if (two && K2.rival.note) notes.push(rv + '：' + K2.rival.note);
    $('cs-co2-note').textContent = '資料來自經濟部商工登記開放資料（data.gcis.nat.gov.tw），負責人與董監事的姓名是依法公開的登記內容，這裡照登記原樣列出。只收正在營運的公司，已解散的舊公司不會出現。資本額是登記的數字，不是營收。「沒有登記」多半是有限公司或外國公司分公司，本來就沒有實收資本這一欄。外國公司在台分公司只看得到在台負責人。' + (notes.length ? ' ' + notes.join('；') : '');
    var B = D.behind || [];
    if (B.length) $('cs-behind').innerHTML = B.map(function(s){ return '<li>' + esc(s) + '</li>'; }).join(''); else hide('cs-sec-behind');
  } else { hide('cs-sec-co2'); hide('cs-sec-behind'); }

  function list(sec, id, arr, link){
    if (!$(id)) return;
    if (!arr || !arr.length){ hide(sec); return; }
    $(id).innerHTML = arr.map(function(s){
      return '<li>' + (link ? '<a href="' + esc(s) + '" target="_blank" rel="noopener">' + esc(s) + '</a>' : esc(s)) + '</li>';
    }).join('');
  }
  list('cs-sec-observations', 'cs-observations', D.observations);
  list('cs-sec-inferences', 'cs-inferences', D.inferences);
  list('cs-sec-gaps', 'cs-gaps', D.full === true ? D.gaps : null);
  list('cs-sec-sources', 'cs-sources', D.sources, true);
  try { if (window.self === window.top && location.protocol === 'file:') $('cs-print-hint').style.display = ''; } catch (e) {}
})();
</script>
</div>
```
