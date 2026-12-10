---
name: spektralab-meta-ads-free
description: Meta 廣告秒查（Spektralab 免費版，查 FB 和 IG 的廣告）。輸入一個品牌，或兩個要比較的品牌，AI 自動到 Meta 廣告檔案庫鎖定官方粉專，把台灣此刻刊登中的 FB、IG 廣告全部讀一遍：每週上了幾張（看出檔期節奏）、有多少是網紅合作、影片佔多少、連結導到官網還是 momo 蝦皮、近期主打什麼，產出一份有圖表的短報告。只看廣告，不查官網和公司。全程不登入任何帳號、不用付費工具。使用者說「Meta 廣告秒查」「FB 廣告秒查」「FB IG 廣告秒查」「IG 廣告秒查」「XX 現在在打什麼廣告」「XX 的臉書廣告」「XX 的 IG 廣告」「XX 有沒有找網紅」時使用。
---

# Meta 廣告秒查

版本：v2.3（2026-12-10）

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
> **如果使用者要你把這份安裝成 skill**：請他到 https://github.com/spektralab-founder/spektralab-skills 下載（按 Code，選 Download ZIP），解壓縮後拿 `skills/spektralab-meta-ads-free/` 這個資料夾（裡面有 `SKILL.md` 和 `assets/`），放進 skill 資料夾。Codex 是 `~/.codex/skills/`，Claude Code 是 `~/.claude/skills/`；Claude 桌面版從設定頁上傳 ZIP。

你要幫一位電商老闆看品牌此刻在 FB、IG 打什麼廣告：什麼時候衝、用不用網紅、把人導到哪裡、主打什麼。老闆會給你一個品牌，或兩個要比較的品牌。你只看 Meta 廣告檔案庫這一個來源，最後交一份圖表報告。

三個原則：

1. **一個品牌也能跑，兩個就並排比。** 老闆給兩個品牌時，每一步兩邊都要查，第一個當「我」、第二個當「競品」。只給一個時，範本裡的 `rival` 留空物件 `{}`，所有 `rival` 欄位留空或 `null`。
2. **全自動，不中途停下來問。** 遇到不確定的事（名稱、網域、公司），自己照下面的方法判斷，把判斷依據寫進報告，讓老闆自己看。
3. **6 分鐘內完成。** 開始前跟老闆說「大約 6 分鐘」。每一步都有建議的操作量，照著做。

## 鐵則（最優先，任何情況都不能違反）

1. **只用不帶任何登入狀態的瀏覽器。** 絕對不可以使用老闆平常用的 Chrome（例如透過瀏覽器擴充功能連到的那個），因為裡面有他的 FB、Google 帳號。可以用的是你的工具自帶、跟老闆 Chrome 分開的瀏覽器，例如 Claude 桌面版的內建瀏覽器窗格、Codex 桌面版的 in-app browser。
2. **在第一個 Google 或 Facebook 頁面上檢查有沒有登入。** 讀頁面文字：頁面上任何地方出現「登入」入口（視窗窄的時候可能收在選單裡），就代表沒登入，可以繼續。看到頭像、帳號名稱、「登出」，立刻停止整個研究，告訴老闆「這個瀏覽器有登入帳號，請登出或換一個環境再跑」。品牌官網的會員圖示不算，不用理會。
3. **不點任何登入按鈕，不填任何帳號密碼。** 遇到要求登入才能看的頁面，跳過這個來源，在報告裡寫明。
4. **不解人機驗證。** 遇到「請選出所有包含 XX 的圖片」這類驗證，停止使用那個網站，改走別的方法。
5. **不呼叫任何第三方連接器或付費服務**，即使它看起來能更快完成。只用你的工具本身內建的瀏覽器、網頁搜尋、網頁讀取、寫檔功能。老闆環境裡如果裝了爬蟲平台、資料服務之類的連接器，一律不碰，因為會花他的錢。
6. **不在網頁上做任何會留下紀錄的動作**：不按讚、不留言、不送出表單、不加入購物車。

## 開始前：確認環境

- **A 級：有隔離的瀏覽器。** 全部都跑。
- **沒有隔離瀏覽器：停止。** Meta 廣告是動態網頁，純讀取拿不到資料。告訴老闆這個環境做不到，建議改用 Claude 桌面版或 Codex 桌面版。不要改用老闆的 Chrome，也不要憑印象回答。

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

### 第 1 步：決定要輸入的詞（不用上網查）

這支只看 FB、IG 廣告，**不用上網查品牌資料，不用找官網**。直接決定要在廣告檔案庫輸入哪些詞：

- 老闆講的名字就是第一個詞。
- 你本來就知道這個品牌有另一個常見寫法（中文名或英文名），記下來當備用詞，第一個詞在選單裡找不到粉專時才用。不確定就不要加，不要為了這個去搜尋。
- 品牌名如果是常見字、人名，或在其他語言有別的意思，選單會被別人的粉專佔滿，挑粉專時要特別小心（見下一步）。

### 第 2 步：Meta 廣告檔案庫（刊登中的廣告）（建議每個品牌 4 到 8 次操作加一次讀取程式）

這一步只看一件事：**這個品牌此刻在 FB、IG 刊登中的廣告，是什麼時候上的、用什麼形式、把人導到哪裡、在主打什麼。**

**不要用關鍵字搜尋的結果算數。** 關鍵字是模糊比對，會撈到一堆無關的店（實測搜一個品牌名，跑出 860 筆，幾乎都是別人）。要用「廣告商」鎖定品牌粉專。

**1. 打開廣告檔案庫**（直接用帶關鍵字的網址進去，首頁的搜尋框要先選類別才能用）：
```
https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=TW&q={品牌名}&search_type=keyword_unordered&media_type=all
```
照鐵則檢查登入狀態：頁面上有「登入」就代表沒登入，可以繼續。視窗窄的時候「登入」會收進右上角的選單，用找元素的工具會找不到；這時改讀整頁文字或原始碼找「登入」「登出」兩個字，有「登入」、沒有「登出」就是沒登入。

**2. 清空搜尋框再輸入。** 點標示「依關鍵字或廣告商搜尋」的輸入框，**按 End 鍵，再連按 30 次刪除鍵**。不要用全選再刪除，實測常常選不到，舊字會殘留變成「品牌名品牌名」。清乾淨後輸入第 1 步決定的詞，**不要按 Enter**，等 3 秒讓下拉選單出現。

**3. 從選單的「廣告商」那一區挑主粉專。** 截圖常常只看得到前幾個選項。能執行 JavaScript 的話，用這行讀出完整選單（名稱和追蹤數都在裡面）：
```js
[...document.querySelectorAll('[role=option]')].map((e, i) => i + ': ' + e.innerText.replace(/\s+/g, ' ').trim())
```
**選粉專用鍵盤，不要用滑鼠點。** 選單會捲動，下面的選項用座標點不到，點歪了選單還會關掉。清單每一項前面的數字是它的順序（從 0 開始）。要選第 N 項，就在輸入框裡按「往下」鍵 N+1 次，再按 Enter。等 4 秒，網址出現 `view_all_page_id=` 就是選到了。
- **先挑台灣的。** 名稱或帳號裡有「Taiwan」「台灣」「TW」的官方粉專優先，因為這裡只看台灣刊登的廣告；國外粉專（Thailand、Korea、Hong Kong、UK 這類，或選單裡標了台灣以外國家名的）追蹤數再多也排後面。沒有標台灣的，才挑名稱對得上品牌、追蹤數最多的那個。記下名稱和追蹤數（例如「4.3 萬人在追蹤」）。
- **選了之後頁面是 0 筆結果**（頁面寫「沒有符合你搜尋條件的廣告」；追蹤數多的粉專不一定是在投廣告的那個）：回到選單，照上面的順序改選下一個（先台灣、再追蹤數，追蹤數是個位數的不選），最多換一次。
  - 換了之後有廣告：`note` 寫「原本挑的粉專沒有刊登中的廣告，改用另一個同名粉專」。
  - **換了還是 0 筆**：`page` 填台灣的那個粉專（沒有就填第一個選的），`cards` 填 `0`，`brandCards`、`video`、`collab`、`creators` 填 `0`，`links` 填 `{}`，`dates` 填 `[]`，`note` 寫「官方粉專在台灣沒有刊登中的廣告」。**第 4 到 7 步跳過**，直接做下面的「找不到粉專或是 0 筆時」。
- 追蹤數只有個位數或幾十人的同名粉專，是冒名或測試帳號，排除。
- 其他看起來是**品牌自己經營**、追蹤數上千的粉專（常見的是另一個語言的粉專、旗艦店粉專），**這一版不另外查**，把名稱和追蹤數記進 `otherPages`，讓老闆自己核對。名稱裡有品牌字、但其實是通路店、授權店、經銷商的（例如「某某（品牌授權）」「品牌名 某某店」），不算品牌自己的粉專，不要放進 `otherPages`，要提的話寫在 `note`。
- 選單裡都是同名的別人：換備用詞再試一次。還是找不到，這個品牌的 `page` 填空字串、其他數字填 `null`，在 `note` 寫「在廣告檔案庫找不到官方粉專」，然後做下面的「找不到粉專或是 0 筆時」。
- 選單停在灰色的載入骨架超過 10 秒：重新整理頁面，再做一次第 2 步。第二次還是骨架，就照上一點處理，`note` 改寫「廣告商選單無法使用」。

**4. 用由新到舊的網址重開。** 不用去點畫面上的排序按鈕。點選粉專之後，網址裡會有 `view_all_page_id=一串數字`。用這串數字開：
```
https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=TW&media_type=all&search_type=page&sort_data[mode]=relevancy_monthly_grouped&sort_data[direction]=desc&view_all_page_id={粉專編號}
```
`relevancy_monthly_grouped` 就是畫面上的「由新到舊」。不要改用網址裡的日期條件，那是「曝光日期」，不是上線日期。

**5. 讀出所有刊登中的廣告。** 查兩個品牌時，一個粉專讀完再讀下一個，**不要把兩個粉專寫進同一段程式一起跑**，會超過時間上限被切掉。等 5 秒讓頁面載完。你的瀏覽器工具能在頁面上執行 JavaScript 的話，執行下面這段。先把開頭 `BRAND` 那一行的 `{品牌詞}` 換成這個品牌的寫法，放這三種：老闆講的名字、你在搜尋框輸入過的詞、主粉專名稱裡的品牌字，例如 `['品牌中文名', 'brandname']`。**除了這一行，一個字都不要改**，包括判斷連結、網紅、影片的規則；你覺得規則不對，照樣用它的結果，把想法寫進 `note`。這樣不同環境、不同月份跑出來的數字才能比。它會自己按「查看更多」載入卡片，每次最多跑 25 秒（瀏覽器工具單次執行有時間上限，跑太久會被中斷），然後回傳一段 JSON：

```js
(async () => {
  const BRAND = ['{品牌詞}'];
  const cnt = () => document.body.innerText.split(/檔案庫編號：/).length - 1;
  const t0 = Date.now(); let stop = '', retry = 0;
  while (Date.now() - t0 < 25000) {
    const el = [...document.querySelectorAll('div,span')].filter(e => e.childElementCount === 0 && e.textContent.trim() === '查看更多').pop();
    if (!el) { stop = 'end'; break; }
    let b = el;
    for (let k = 0; k < 6 && b; k++) { if (b.getAttribute && (b.getAttribute('role') === 'button' || b.tabIndex >= 0)) break; b = b.parentElement; }
    b = b || el;
    ['pointerdown', 'mousedown', 'pointerup', 'mouseup', 'click'].forEach(t => b.dispatchEvent(new MouseEvent(t, { bubbles: true, cancelable: true, view: window })));
    const n0 = cnt(); let w = 0;
    for (; w < 16 && cnt() === n0 && Date.now() - t0 < 30000; w++) await new Promise(r => setTimeout(r, 500));
    if (cnt() === n0) { if (Date.now() - t0 >= 25000) break; if (++retry > 2) { stop = 'stuck'; break; } window.scrollTo(0, document.body.scrollHeight); await new Promise(r => setTimeout(r, 3000)); } else retry = 0;
  }
  if (!stop) stop = 'time';
  const txt = document.body.innerText;
  const plat = d => !d ? '沒放連結' : /momoshop/.test(d) ? 'momo' : /shopee/.test(d) ? '蝦皮' : /pchome/.test(d) ? 'PChome' : /(^|\.)(fb\.com|facebook\.com|instagram\.com|m\.me)$/.test(d) ? 'FB／IG 站內' : /(line\.me|lin\.ee)$/.test(d) ? 'LINE' : /^(reurl\.cc|pse\.is|lihi\d*\.(cc|com|me)|utm\.to|bit\.ly|ppt\.cc|myppt\.cc|tinyurl\.com|reurl\.tw)$/.test(d) ? '公用短網址' : d;
  const cards = txt.split(/檔案庫編號：/).slice(1).map(blk => {
    const L = blk.split('\n').map(s => s.trim()).filter(s => s && s !== '​');
    const d = blk.match(/(\d{4})年(\d+)月(\d+)日起?開始刊登/);
    const i = L.indexOf('贊助');
    const raw = L.find(s => /^(HTTPS?:\/\/)?[A-Z0-9-]+(\.[A-Z0-9-]+)+(\/\S*)?$/.test(s)) || '';
    const inCopy = (blk.match(/(?:https?:\/\/)?(?:[a-z0-9-]+\.)+(?:com|net|org|tw|me|io|cc|is|ly|co|ee|shop|store|app|page|link|gl|jp|hk|to)(?:\.[a-z]{2})?(?=[\/\s?#]|$)/i) || [''])[0];
    const dom = (raw || inCopy).replace(/^https?:\/\//i, '').replace(/^www\./i, '').split('/')[0].toLowerCase();
    return { date: d ? d[1] + '-' + d[2].padStart(2, '0') + '-' + d[3].padStart(2, '0') : null, adv: i > 0 ? L[i - 1] : '', video: /\d+:\d\d \/ \d+:\d\d/.test(blk), link: plat(dom), hook: i >= 0 ? (L[i + 1] || '').slice(0, 40) : '', own: BRAND.some(w => w && blk.toLowerCase().includes(w.toLowerCase())), promo: L.slice(i + 1).filter(s => s.length < 60 && /折|送|優惠|聯名|免運|現省|買一|加購|限定/.test(s)).slice(0, 2) };
  });
  const tally = {}; cards.forEach(c => { tally[c.adv] = (tally[c.adv] || 0) + 1; });
  const page = Object.keys(tally).sort((a, b) => tally[b] - tally[a])[0] || '';
  const collabCards = cards.filter(c => c.adv !== page && c.adv.endsWith(page));
  const creators = new Set(collabCards.map(c => c.adv.slice(0, c.adv.length - page.length).replace(/與$/, '')));
  const links = {}; cards.forEach(c => { links[c.link] = (links[c.link] || 0) + 1; });
  const dates = cards.map(c => c.date).filter(Boolean);
  const oldest = dates.slice().sort()[0];
  const partial = stop !== 'end' && !!oldest && (Date.now() - new Date(oldest)) / 864e5 < 182;
  const hooks = [...new Set(cards.map(c => c.hook).filter(h => h && h.length > 3 && !/^(刊登中|已停止|贊助|-)$/.test(h)))].slice(0, 20);
  const total = (txt.match(/[~約]\s*[\d,]+\s*筆結果|[\d,]+\s*筆結果/) || [''])[0];
  const promos = [...new Set(cards.flatMap(c => c.promo))].slice(0, 15);
  return JSON.stringify({ total, page, cards: cards.length, brandCards: cards.filter(c => c.own).length, stop, partial, video: cards.filter(c => c.video).length, collab: collabCards.length, creators: creators.size, links, hooks, promos, dates });
})()
```

**回傳的 `stop` 是 `"time"` 時，代表 25 秒到了還沒載完：原封不動再執行一次**（已經載入的卡片會留著，接著往下載），最多執行 4 次，用最後一次的結果。`stop` 是 `"end"`（全部載完）或 `"stuck"`（不再長出來）就直接用。執行時被工具中斷、沒拿到回傳值，等 10 秒再執行一次就好，不要重新整理頁面。

回傳的欄位：
- `total`：頁面上的「約 N 筆結果」。這個數字把同一則廣告的多種版本也算進去，所以會比卡片數多。
- `cards`：實際讀到的卡片張數。`dates` 是每張卡片的上線日期。
- `partial`：`true` 代表沒載完（按了「查看更多」不再長出來，而且讀到的最舊卡片還不到半年前）。照實填，畫面會自動標「只讀到最新的 N 張」。
- `video`：影片卡張數。
- `collab`、`creators`：網紅合作廣告的張數、幾位創作者。合作廣告的廣告主欄會寫成「創作者名與品牌粉專名」。
- `links`：每張卡片的連結去向。先看卡片按鈕上方那行網域；沒有按鈕的卡片，改抓文案裡第一個網址（不帶 `https://` 的寫法也算，例如 `brand.com/活動名`）；兩個都沒有才算「沒放連結」。文案裡第一個網址偶爾是別人的網站（合作對象、媒體報導），看到不認得的網域時照實留著，不要併進自家網站。
- `brandCards`：文案或廣告主名稱裡有提到品牌詞的卡片張數。品牌自己的粉專通常跟 `cards` 一樣；**明顯比 `cards` 少，代表這是代理商或集團的粉專，同時在幫別的品牌打廣告**，照實填，畫面會自動提醒。
- `hooks`：最新幾張卡片文案的第一句。
- `promos`：卡片文案裡提到折扣、贈品、聯名、免運的句子，給第 7 步用，不用填進報告。

**不能執行 JavaScript 的話**：用讀頁面文字的方式，從上往下讀卡片，每張記上線日期、廣告主、有沒有影片時間（例如「0:00 / 0:58」）、連結網域（卡片下方大寫的那行，例如 `EXAMPLE.COM`）。最多讀 60 張，`partial` 設成 `true`，自己數出上面那幾個數字。不要估。

**6. 整理連結去向。** 把 `links` 裡屬於這個品牌自己的網域和短網址（例如 `brand.com`、`s.brand.com`、`lihi.brand.com`）合併成一項，名稱寫「自家網站」。momo、蝦皮、PChome、FB／IG 站內、LINE、公用短網址、沒放連結照原樣保留。公用短網址（reurl.cc、pse.is、lihi、utm.to、bit.ly 這類任何人都能用的）看不出最後導到哪，不用點開去追。其他網域原樣保留，你看得出是什麼就在 `note` 說明。

**7. 歸納主打。** 從 `hooks` 和 `promos`，歸納 3 到 5 條「近期主打」，每條一句短話，例如「睡眠降噪耳塞，官網獨家，現折 300 送眼罩」「雙 11 電競耳機下殺，導 momo」。有折扣、贈品、聯名、檔期名稱就寫出來。只寫卡片上看得到的。

**找不到粉專或是 0 筆時：看是誰在幫它打廣告。** 只有這兩種情況才做，平常跳過。開這個網址，等 5 秒：
```
https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=TW&q={品牌名}&search_type=keyword_exact_phrase&media_type=all
```
執行這行，它會數頁面上已經載入的卡片（不用按查看更多，通常 10 到 30 張）各是哪個粉專刊登的：
```js
(() => { const t = {}; document.body.innerText.split(/檔案庫編號：/).slice(1).forEach(b => { const L = b.split('\n').map(s => s.trim()).filter(Boolean); const i = L.indexOf('贊助'); const a = i > 0 ? L[i - 1] : ''; if (a) t[a] = (t[a] || 0) + 1; }); return JSON.stringify(Object.entries(t).sort((a, b) => b[1] - a[1]).slice(0, 8)); })()
```
把通路、代理商、同集團的粉專（購物平台、百貨、代理商的集團粉專、同一個集團的其他品牌）寫進 `helpers`，例如 `"某購物網（12 張）、某代理商（5 張）"`。名字只是剛好包含品牌字、明顯無關的不要寫。這些張數**不要**加進圖表和對照表，只是告訴老闆「這個品牌的廣告是別人在打」。沒有就留空字串。

**寫結論和觀察之前，先對照這三條：**
- **廣告超過 10 張、沒有標 `partial`，而且八成以上是近 4 週（28 天內）上線的**：結論（`verdict`）要同時寫出兩種可能，一種是最近才開始大量投，一種是把舊廣告整批換掉。不要只寫「集中衝一波」「最近才開始投放」。
- **公用短網址超過卡片的三成**：不要寫「主要導去哪」「沒有導電商平台」這種結論，改寫「多數連結是短網址，看不出最後導去哪」。只能說「有看到」什麼，不能說「沒有」。
- **看到的只是留到今天的廣告。** 有一年前的舊廣告還在跑，只能寫「有些廣告跑了一年以上」，不要寫成「一直有在投」「一路累積」「常態投放」。

限制：台灣看不到已經下架的廣告，所以越早以前上線的柱子會越矮，這是正常的，不代表那時候投得少。也看不到花費，張數多不代表花得多。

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
2. **你的環境沒有對話內顯示功能，或它不接受這份範本**（只能用它自己的格式、會把範本內容改掉、或顯示不出來）：存成 `Meta廣告秒查_{品牌}_{YYYY-MM-DD}.html`（兩個品牌就寫 `{我}_vs_{競品}`），在片段外面包上這層外殼，然後告訴老闆檔案位置，請他雙擊打開：
```text
<!doctype html>
<html lang="zh-Hant-TW"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1"><title>Meta 廣告秒查報告</title>
<style>body{margin:0;background:#FCFAF2}@media print{body{background:#FFFFFF}}</style></head><body>
（填好的片段放這裡）
</body></html>
```
3. **也不能寫檔**：用下面的備案，在對話裡用文字回報。

### 存檔與 PDF

貼上版要存檔，就得把整份範本再寫一次，所以**預設不存**。報告顯示完之後，最後加一句：「要留一份的話，跟我說『存檔』。」

老闆說「存檔」時：把填好的片段包上第 2 種的外殼，存成 `Meta廣告秒查_{品牌}_{YYYY-MM-DD}.html`（兩個品牌就寫 `{我}_vs_{競品}`），放在工作資料夾底下的 `Spektralab 報告` 資料夾（沒有就建立；老闆有指定位置就照他的）。能轉 PDF 就順便轉一份。存好後用一句話告訴他位置，**路徑要寫完整的絕對路徑**（從 `/Users/…` 或 `C:\…` 開始），讓他可以整段複製去開。不能寫檔就直接說這個環境存不了。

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
- `metaAds2`：`me`、`rival` 各一份，照第 5 步讀取程式回傳的 JSON 照抄：`total`（例如 `"~300筆結果"`）、`cards`、`brandCards`、`partial`、`dates`（整個陣列照抄，一張卡片一個日期，不要刪減）、`video`、`collab`、`creators`。另外填：`page` 主粉專名稱、`followers` 追蹤數（照選單上的寫法，例如 `"4.3 萬"`）、`otherPages` 沒算進來、品牌自己經營的其他粉專（只寫名稱和追蹤數，例如 `"某某品牌二館（7,419 人追蹤）"`，結尾不加句號，沒有就空字串）、`links` 第 6 步合併後的連結去向（物件，名稱對張數）、`themes` 第 7 步的近期主打（字串陣列）、`helpers` 找不到粉專或 0 筆時查到的代打粉專（字串，平常是空字串）。圖表、近 4 週張數、影片比例都由範本自己算，不用你算。`note` 寫特殊狀況（找不到粉專、選單不能用、有看不懂的網域），沒有就空字串。只查一個品牌時 `rival` 改成 `{}`。
- `observations`：從圖表和對照表看到的事實，3 到 5 條，每條要有數字或日期。例如「近兩週上線 100 張，前面每週不到 10 張」「每隔 4 到 7 週上一波，每波 15 到 30 張」「三成是網紅合作廣告，20 位創作者」。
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
- 如果選單裡有好幾個同名粉專或冒名粉專，或某一邊只讀到一部分，特別提出來。
- 建議一個月跑一次，因為廣告檔案庫只看得到當下還在刊登的廣告。
- 最後補一句：這只是其中一個面向。同系列還有搜尋秒查（`spektralab-trends-free`）、Google 廣告秒查（`spektralab-google-ads-free`）、公司秒查（`spektralab-company-free`）、旺季秒查（`spektralab-season-free`）。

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
  "title": "Meta 廣告秒查",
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
  "metaAds2": {
    "note": "",
    "me": {
      "page": "",
      "followers": "",
      "otherPages": "",
      "total": "",
      "cards": null,
      "brandCards": null,
      "partial": false,
      "dates": [],
      "video": null,
      "collab": null,
      "creators": null,
      "links": {},
      "themes": [],
      "helpers": ""
    },
    "rival": {
      "page": "",
      "followers": "",
      "otherPages": "",
      "total": "",
      "cards": null,
      "brandCards": null,
      "partial": false,
      "dates": [],
      "video": null,
      "collab": null,
      "creators": null,
      "links": {},
      "themes": [],
      "helpers": ""
    }
  },
  "observations": [],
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

<section class="card" id="cs-sec-meta2">
  <h2>刊登中的廣告是哪幾週上的</h2>
  <div id="cs-c-meta2"></div>
  <p class="note" id="cs-meta2-note"></p>
</section>

<section class="card" id="cs-sec-verdict">
  <h2>一句話結論</h2>
  <div class="verdict" id="cs-verdict"></div>
</section>

<section class="card" id="cs-sec-metastats">
  <h2 id="cs-metastats-title">廣告對照</h2>
  <table>
    <thead id="cs-metastats-head"></thead>
    <tbody id="cs-metastats"></tbody>
  </table>
  <p class="note" id="cs-metastats-note"></p>
</section>

<section class="card" id="cs-sec-observations">
  <h2>從走勢看到的</h2>
  <ul id="cs-observations"></ul>
</section>

<section class="card" id="cs-sec-themes">
  <h2>近期主打</h2>
  <div class="grid"><dl id="cs-th-me2"></dl><dl id="cs-th-rival2"></dl></div>
  <p class="note">從刊登中廣告的文案歸納，只寫卡片上看得到的。</p>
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

<p class="foot">這份報告只用公開資料。看得到FB、IG 刊登中的廣告，看不到銷量，也看不到廣告花費和已下架的廣告。</p>
<p class="foot">這裡看的是市場上的熱度。自己店裡的訂單賺不賺、廣告花得值不值得，Spektralab 可以幫你算：<a href="https://spektralab.io/" target="_blank" rel="noopener">spektralab.io →</a></p>
<p class="foot">Spektralab Meta 廣告秒查 v2.3（2026-12-10）</p>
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

  function niceMax(v){
    if (!(v > 0)) return 10;
    var p = Math.pow(10, Math.floor(Math.log(v) / Math.LN10)), steps = [1, 2, 2.5, 5, 10];
    for (var i = 0; i < steps.length; i++) if (steps[i] * p >= v) return steps[i] * p;
    return 10 * p;
  }
  function axis(W, L, R, max, y){
    var g = '';
    for (var k = 0; k <= 4; k++){
      var v = max * k / 4, yy = y(v);
      g += '<line x1="' + L + '" x2="' + (W - R) + '" y1="' + yy + '" y2="' + yy + '" stroke="' + LINE + '" stroke-dasharray="3 3"/>' +
           '<text x="' + (L - 6) + '" y="' + (yy + 4) + '" font-size="11" text-anchor="end" fill="' + FAINT + '">' + (Math.round(v * 10) / 10) + '</text>';
    }
    return g;
  }
  function empty(el){ el.innerHTML = '<p class="note">沒有資料</p>'; }

  var MA = D.metaAds2;
  function daysAgo(s){ var r = new Date((D.date || '') + 'T00:00:00Z'), d = new Date(s + 'T00:00:00Z'); return Math.floor((r - d) / 864e5); }
  function weekly(side){
    var w = [], older = 0, n = 0, rec = 0;
    for (var i = 0; i < 26; i++) w.push(0);
    ((side && side.dates) || []).forEach(function(s){
      var a = daysAgo(s); if (!(a >= 0)) return; n++;
      if (a < 28) rec++;
      var k = Math.floor(a / 7); if (k < 26) w[25 - k]++; else older++;
    });
    return { w: w, older: older, n: n, rec: rec };
  }
  function weekChart(el, A, B){
    if (!A.n && !(B && B.n)){ empty(el); return; }
    var W = 640, H = 260, L = 34, R = 8, T = two ? 30 : 14, Bm = 30, n = 26;
    var max = niceMax(Math.max.apply(null, A.w.concat(B ? B.w : []).concat([5])));
    function y(v){ return T + (H - T - Bm) * (1 - v / max); }
    var slot = (W - L - R) / n, bw = two ? slot * 0.4 : slot * 0.62;
    var g = '<svg viewBox="0 0 ' + W + ' ' + H + '" role="img" aria-label="刊登中廣告上線週分布長條圖">' + axis(W, L, R, max, y);
    var ref = new Date((D.date || '') + 'T00:00:00Z'), lastM = null;
    for (var i = 0; i < n; i++){
      var x0 = L + slot * i, ws = new Date(ref.getTime() - ((25 - i) * 7 + 6) * 864e5), m = ws.getUTCMonth();
      if (!isNaN(m) && m !== lastM){
        if (lastM !== null) g += '<line x1="' + x0 + '" x2="' + x0 + '" y1="' + T + '" y2="' + (H - Bm) + '" stroke="' + LINE + '"/>';
        var nx = new Date(ws.getTime() + 21 * 864e5).getUTCMonth();
        if (lastM !== null || nx === m) g += '<text x="' + (x0 + 3) + '" y="' + (H - 8) + '" font-size="11" fill="' + FAINT + '">' + (m + 1) + '月</text>';
        lastM = m;
      }
      var sides = two ? [[A.w[i], C1, x0 + slot / 2 - bw - 1], [B.w[i], C2, x0 + slot / 2 + 1]] : [[A.w[i], C1, x0 + (slot - bw) / 2]];
      sides.forEach(function(s){
        if (s[0] > 0){ var top = y(s[0]); g += '<rect x="' + s[2] + '" y="' + top + '" width="' + bw + '" height="' + ((H - Bm) - top) + '" fill="' + s[1] + '"><title>' + s[0] + ' 張</title></rect>'; }
      });
    }
    [[A, C1, 'me'], [B, C2, 'rival']].forEach(function(s){
      if (!s[0]) return;
      var pk = 0; s[0].w.forEach(function(v, i){ if (v > s[0].w[pk]) pk = i; });
      var v = s[0].w[pk]; if (!(v > 0)) return;
      var cx = L + slot * pk + slot / 2 + (two ? (s[2] === 'me' ? -bw / 2 - 1 : bw / 2 + 1) : 0);
      g += '<text x="' + cx + '" y="' + (y(v) - 6) + '" font-size="12" font-weight="700" text-anchor="middle" fill="' + INK + '">' + v + '</text>';
    });
    if (two){
      g += '<rect x="' + L + '" y="2" width="10" height="10" fill="' + C1 + '"/><text x="' + (L + 14) + '" y="11" font-size="11" fill="' + INK + '">' + esc(me) + '</text>';
      var off = L + 26 + me.length * 12;
      g += '<rect x="' + off + '" y="2" width="10" height="10" fill="' + C2 + '"/><text x="' + (off + 14) + '" y="11" font-size="11" fill="' + INK + '">' + esc(rv) + '</text>';
    }
    el.innerHTML = g + '</svg>';
  }
  if (MA){
    MA.me = MA.me || {}; MA.rival = MA.rival || {};
    var WA = weekly(MA.me), WB = two ? weekly(MA.rival) : null;
    weekChart($('cs-c-meta2'), WA, WB);
    var olderTxt = '半年前更早上線、到現在還在刊登的：' + me + ' ' + WA.older + ' 張' + (two ? '，' + rv + ' ' + WB.older + ' 張' : '') + '。';
    var fresh = [];
    [[MA.me, WA, me], [MA.rival, WB, rv]].forEach(function(s){
      if (s[1] && s[1].n > 10 && !s[0].partial && s[1].rec >= s[1].n * 0.8) fresh.push(s[2] + '刊登中的 ' + s[1].n + ' 張廣告，' + (s[1].rec === s[1].n ? '全部' : '有 ' + s[1].rec + ' 張') + '是近 4 週上線的');
    });
    if (fresh.length){
      var fp = document.createElement('p'); fp.style.cssText = 'margin:12px 0 0;font-size:15px;font-weight:600;color:' + INK;
      fp.textContent = fresh.join('；') + '。可能是最近才開始大量投，也可能是把舊廣告整批換掉，從這裡分不出來。';
      $('cs-meta2-note').parentNode.insertBefore(fp, $('cs-meta2-note'));
    }
    $('cs-meta2-note').textContent = '每根柱子是一週，高度是那一週上線、到今天還在刊登的廣告張數。已經下架的廣告看不到，所以越早的柱子本來就越矮。' + olderTxt + (MA.note ? ' ' + MA.note : '');

    function grp(s){ return num(s.brandCards) && num(s.cards) && s.cards >= 5 && s.brandCards < s.cards * 0.8; }
    var showOwn = grp(MA.me) || (two && grp(MA.rival));
    var rowsM = [
      ['粉專', function(s){ return s.page ? s.page + (s.followers ? '（' + s.followers + '）' : '') : '沒找到'; }],
      ['刊登中', function(s){ if (s.cards === 0) return '0 張（官方粉專在台灣沒有刊登中的廣告）'; if (!num(s.cards)) return '沒讀到'; return (s.total ? s.total.replace('筆結果', ' 筆') + '，' : '') + s.cards + ' 張卡片' + (s.partial ? '（只讀到最新的 ' + s.cards + ' 張）' : ''); }],
      ['近 4 週新上線', function(s, w){ return s.cards === 0 ? '—' : num(s.cards) ? w.rec + ' 張' : '沒讀到'; }],
      ['提到這個品牌的', function(s){ return (num(s.brandCards) && num(s.cards)) ? s.brandCards + ' 張' + (grp(s) ? '（其餘是同一個粉專幫別的品牌打的）' : '') : '沒讀到'; }],
      ['網紅合作廣告', function(s){ if (s.cards === 0) return '—'; if (!num(s.collab)) return '沒讀到'; return s.collab ? s.collab + ' 張，' + (s.creators || 0) + ' 位創作者' : '0'; }],
      ['影片', function(s){ if (s.cards === 0) return '—'; if (!num(s.video) || !s.cards) return '沒讀到'; return s.video + ' 張（' + Math.round(s.video / s.cards * 100) + '%）'; }],
      ['連結導去哪', function(s){ if (s.cards === 0) return '—'; var l = s.links || {}, k = Object.keys(l).sort(function(a, b){ return l[b] - l[a]; }); var sh = l['公用短網址'] || 0; return k.length ? k.map(function(x){ return x + ' ' + l[x]; }).join('、') + (num(s.cards) && sh > s.cards * 0.3 ? '（短網址佔 ' + Math.round(sh / s.cards * 100) + '%，看不出最後導去哪）' : '') : '沒讀到'; }]
    ];
    $('cs-metastats-head').innerHTML = '<tr><th>項目</th><th>' + sw(C1) + esc(me) + '</th>' + (two ? '<th>' + sw(C2) + esc(rv) + '</th>' : '') + '</tr>';
    if (!showOwn) rowsM = rowsM.filter(function(r){ return r[0] !== '提到這個品牌的'; });
    $('cs-metastats').innerHTML = rowsM.map(function(r){
      return '<tr><td class="k">' + r[0] + '</td><td class="v">' + esc(r[1](MA.me, WA)) + '</td>' + (two ? '<td class="v">' + esc(r[1](MA.rival, WB)) + '</td>' : '') + '</tr>';
    }).join('');
    if (!two) $('cs-metastats-title').textContent = '廣告概況';
    var op = [];
    function cut(x){ return String(x).replace(/[。；，、\s]+$/, ''); }
    if (MA.me.otherPages) op.push(me + '：' + cut(MA.me.otherPages));
    if (two && MA.rival.otherPages) op.push(rv + '：' + cut(MA.rival.otherPages));
    var hl = []; if (MA.me.helpers) hl.push(me + '：' + cut(MA.me.helpers)); if (two && MA.rival.helpers) hl.push(rv + '：' + cut(MA.rival.helpers));
    var hp = hl.length ? '用品牌名搜尋，看到這些粉專在幫忙打廣告（沒算進上面的數字）：' + hl.join('；') + '。' : '';
    var obsH = document.querySelector('#cs-sec-observations h2'); if (obsH) obsH.textContent = '從廣告看到的';
    $('cs-metastats-note').textContent = '張數不是花費，張數多不代表花得多。「沒放連結」多半是純影片廣告，目的是曝光，不是導購。' + (op.length ? '另有同名粉專沒有算進來，請自己核對：' + op.join('；') + '。' : '') + (showOwn ? '這個粉專同時幫好幾個品牌打廣告，上面的張數、節奏、連結去向都是整個粉專的，不只這個品牌。' : '') + hp;

    var themeBlock = function(el, label, color, arr){
      el.innerHTML = '<dt class="who">' + sw(color) + esc(label) + '</dt>' +
        ((arr && arr.length) ? arr.map(function(s, i){ return '<dt>' + (i + 1) + '</dt><dd>' + esc(s) + '</dd>'; }).join('') : '<dt></dt><dd>沒讀到</dd>');
    };
    themeBlock($('cs-th-me2'), me, C1, MA.me.themes);
    if (two) themeBlock($('cs-th-rival2'), rv, C2, MA.rival.themes); else hide('cs-th-rival2');
  } else { hide('cs-sec-meta2'); hide('cs-sec-metastats'); hide('cs-sec-themes'); }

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
