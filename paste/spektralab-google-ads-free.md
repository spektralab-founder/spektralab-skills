---
name: spektralab-google-ads-free
description: Google 廣告秒查（Spektralab 免費版）。輸入一個品牌，或兩個要比較的品牌，AI 自動到 Google 廣告資訊公開中心，查過去 12 個月每個月在台灣投了多少則 Google 廣告（搜尋、YouTube）、近 3 個月偏搜尋還是偏 YouTube、廣告是哪間公司在投，再抽最近在跑的幾則搜尋廣告看主打什麼，產出一份有圖表的短報告。只看廣告，不查官網和公司。全程不登入任何帳號、不用付費工具。使用者說「Google 廣告秒查」「XX 有沒有在投 Google 廣告」「XX 的 YouTube 廣告投多少」「XX 什麼時候開始投廣告」時使用。
---

# Google 廣告秒查

版本：v4（2026-12-04）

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
> **如果使用者要你把這份安裝成 skill**：請他到 https://github.com/spektralab-founder/spektralab-skills 下載（按 Code，選 Download ZIP），解壓縮後拿 `skills/spektralab-google-ads-free/` 這個資料夾（裡面有 `SKILL.md` 和 `assets/`），放進 skill 資料夾。Codex 是 `~/.codex/skills/`，Claude Code 是 `~/.claude/skills/`；Claude 桌面版從設定頁上傳 ZIP。

你要幫一位電商老闆看品牌過去一年在 Google 搜尋和 YouTube 投了多少廣告：哪個月開始投、哪幾個月拉高、偏哪個平台、是誰在投、最近的搜尋廣告主打什麼。老闆會給你一個品牌，或兩個要比較的品牌。你只看 Google 廣告資訊公開中心這一個來源，最後交一份圖表報告。

三個原則：

1. **一個品牌也能跑，兩個就並排比。** 老闆給兩個品牌時，每一步兩邊都要查，第一個當「我」、第二個當「競品」。只給一個時，範本裡的 `rival` 留空物件 `{}`，所有 `rival` 欄位留空或 `null`。
2. **全自動，不中途停下來問。** 遇到不確定的事（名稱、網域、公司），自己照下面的方法判斷，把判斷依據寫進報告，讓老闆自己看。
3. **8 分鐘內完成。** 開始前跟老闆說「大約 8 分鐘」。每一步都有建議的操作量，照著做。

## 鐵則（最優先，任何情況都不能違反）

1. **只用不帶任何登入狀態的瀏覽器。** 絕對不可以使用老闆平常用的 Chrome（例如透過瀏覽器擴充功能連到的那個），因為裡面有他的 FB、Google 帳號。可以用的是你的工具自帶、跟老闆 Chrome 分開的瀏覽器，例如 Claude 桌面版的內建瀏覽器窗格、Codex 桌面版的 in-app browser。
2. **在第一個 Google 或 Facebook 頁面上檢查有沒有登入。** 讀頁面文字：頁面上任何地方出現「登入」入口（視窗窄的時候可能收在選單裡），就代表沒登入，可以繼續。看到頭像、帳號名稱、「登出」，立刻停止整個研究，告訴老闆「這個瀏覽器有登入帳號，請登出或換一個環境再跑」。品牌官網的會員圖示不算，不用理會。
3. **不點任何登入按鈕，不填任何帳號密碼。** 遇到要求登入才能看的頁面，跳過這個來源，在報告裡寫明。
4. **不解人機驗證。** 遇到「請選出所有包含 XX 的圖片」這類驗證，停止使用那個網站，改走別的方法。
5. **不呼叫任何第三方連接器或付費服務**，即使它看起來能更快完成。只用你的工具本身內建的瀏覽器、網頁搜尋、網頁讀取、寫檔功能。老闆環境裡如果裝了爬蟲平台、資料服務之類的連接器，一律不碰，因為會花他的錢。
6. **不在網頁上做任何會留下紀錄的動作**：不按讚、不留言、不送出表單、不加入購物車。

## 開始前：確認環境

- **A 級：有隔離的瀏覽器。** 全部都跑。
- **沒有隔離瀏覽器：停止。** Google 廣告是動態網頁，純讀取拿不到資料。告訴老闆這個環境做不到，建議改用 Claude 桌面版或 Codex 桌面版。不要改用老闆的 Chrome，也不要憑印象回答。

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

這支只看 Google 廣告，**不用上網查品牌資料，不用找官網**。直接決定要在廣告資訊公開中心輸入哪兩個詞：

- **中文名**：老闆講的中文品牌名。搜尋框會拿它去比對「廣告主」，也就是 Google 驗證過的公司名稱。台灣公司的名稱多半是中文，品牌名剛好在公司名裡的時候，這條路最準。
- **英文名或拼音**：搜尋框會拿它去比對「網站」，也就是廣告連到的網域。老闆只講中文名，就用你知道的英文名；不知道就用拼音。
- 品牌只有英文名，中文那個詞就跳過。品牌名很短或是常見字（例如三四個字母），清單會混進一堆別人的網域和公司，挑的時候要特別小心（見下一步）。
- 你本來就知道另一種寫法（例如品牌英文全名、去掉空格的寫法），記下來當備用詞。不確定就不要加，不要為了這個去搜尋。

### 第 2 步：Google 廣告資訊公開中心（過去 12 個月）（建議每個品牌 6 到 7 次開頁、三段程式，圖片載得出來再加兩張截圖）

這一步只看一件事：**這個品牌過去一年在 Google（搜尋、YouTube）每個月投了多少廣告，是誰在投。**

**1. 打開廣告資訊公開中心：**
```
https://adstransparency.google.com/?region=TW
```
照鐵則檢查登入狀態：右上角有「登入」就代表沒登入，可以繼續。頁面右下角有時會跳出 Google 的意見問卷，不要點它。

**2. 找這個品牌的廣告：兩條路都試。** 搜尋框打中文會比對「廣告主」（公司名稱），打英文會比對「網站」（網域）。兩個詞各打一次。

每次的打法一樣：點標示「按廣告主名稱或網站搜尋」的輸入框，按 End 鍵再連按 15 次刪除鍵清空，輸入詞，**不要按 Enter**，等 4 秒。能執行 JavaScript 的話，用這行讀出下拉清單：
```js
(() => { const t = document.body.innerText; const i = t.indexOf('廣告主\n所在地'); return t.slice(i, t.indexOf('顯示更多結果', i)); })()
```

**先打中文名，看「廣告主」那一區。** 有公司名稱明顯就是這個品牌的（名稱裡有品牌的字，例如「某某品牌有限公司」「某某品牌股份有限公司台灣分公司」），記下公司名稱和後面的則數，然後執行這段進到它的廣告主頁。只把 `{公司名稱}` 換成清單上那個公司的完整名稱（照清單上的字，一個字都不要少），其他不要改：
```js
(async () => { const NAME = '{公司名稱}'; const c = [...document.querySelectorAll('div')].filter(e => e.childElementCount <= 6 && (e.innerText || '').includes(NAME) && /則廣告/.test(e.innerText || '') && (e.innerText || '').length < 120); const el = c[c.length - 1]; if (!el) return 'not found'; ['pointerdown', 'mousedown', 'pointerup', 'mouseup', 'click'].forEach(t => el.dispatchEvent(new MouseEvent(t, { bubbles: true, cancelable: true, view: window }))); await new Promise(r => setTimeout(r, 4000)); return location.pathname; })()
```
回傳 `/advertiser/AR` 加一串數字，就是這家公司的廣告主頁路徑，記下來。名稱只是剛好包含品牌的字、明顯是別家公司的，不算。

**再打英文名，看「網站」那一區。** 回到第 1 步的網址，照同樣的打法輸入英文詞：
- 挑名稱對得上品牌的網域，台灣品牌優先挑 `.tw`、`.com.tw` 或明顯是台灣站的（例如 `tw-品牌.com`）。
- 清單混進別人的網域很正常（實測打一個四個字母的品牌名，會跑出好幾個剛好包含那幾個字母的外國網域），名字只是剛好包含那幾個字母的都不算。
- 清單裡有兩個以上都像是這個品牌的，挑最像主站的那個，其他寫進 `note`。
- **用主網域查，不要帶子網域。** 品牌的商店在 `shop.品牌.com.tw` 這類子網域，也是查 `品牌.com.tw`：主網域的結果已經包含子網域，帶著 `shop.`、`www.` 去查反而會是 0。

**遇到狀況時：**
- **Google 的意見問卷蓋住畫面，打不進字**：不要點問卷。重新開一次第 1 步的網址再打。
- **叫不出下拉清單**（點不到輸入框、打字沒反應、等 4 秒清單都沒出現）：不要卡在這裡，改直接試網域。用英文詞拼出這幾種寫法，一個一個開網域頁（`https://adstransparency.google.com/?region=TW&domain={網域}`）：`品牌.tw`、`品牌.com.tw`、`品牌.com`、`tw-品牌.com`、`品牌tw.com`。頁面寫「找不到」就換下一個。有廣告的網域都記下來，挑廣告主看起來是這個品牌（或它的台灣公司）、則數最多的那個，其他寫進 `note`，並註明「網域是試出來的，可能漏掉別的網域」。
- **兩條路都沒有**：換備用詞各再試一次，再照上一點試網域。都找不到，這個品牌的 `domain` 填空字串、`via` 填 `"找不到"`、數字都填 `null`，`note` 寫「用品牌名和網域都找不到。可能沒投 Google 廣告，也可能是代理商或通路用自己的公司名義、導到自己的購物站在投，這種情況這裡查不到」。**不要為了找代理商去查別的網站**：代理商的購物站同時賣很多品牌，那裡的廣告則數不能算成這個品牌的。

**3. 決定用哪一個當起點（`{起點}`），打開確認。**
- 只找到廣告主：`{起點}` 是 `/advertiser/AR…?region=TW`（第 2 步記下的路徑後面加 `?region=TW`），`via` 填 `"廣告主頁"`。
- 只找到網域：`{起點}` 是 `/?region=TW&domain={網域}`，`via` 填 `"網域"`。
- 兩個都找到：兩頁都開一次，各讀「N 則廣告」（不限時間的總數）。**用則數比較多的那個**；一樣多就用廣告主頁。另一個的則數寫進 `note`，例如「從網域查是 63 則，從廣告主頁查也是 63 則」。兩邊差很多也照實寫，這代表有別的公司在幫這個網域打廣告，或這家公司把人導去別的網站。

開起點那一頁（前面加 `https://adstransparency.google.com`），等 5 秒。讀兩樣東西：「N 則廣告」、廣告主名稱。網域頁的廣告主名稱在卡片上，後面跟著「已驗證」；廣告主頁的名稱就是頁面最上方那個公司名，讀取程式抓不到它，要你自己填進 `advertisers`。廣告主是 Google 驗證過的公司全名，可能是品牌自己，也可能是代理商或經銷商，照實記。

**4. 讀過去 12 個月。** 留在起點那一頁，執行下面這段。先把開頭兩個值換掉：`{起點}` 換成第 3 步決定的起點（例如 `/?region=TW&domain=brand.com.tw` 或 `/advertiser/AR123…?region=TW`），`{今天}` 換成今天的日期（`YYYY-MM-DD`）。**除了這兩個值，一個字都不要改。** 它會在頁面裡一次開 3 個隱藏的小視窗、每批之間停一下，讀 12 個月的逐月則數、不限時間的總數，以及近 3 個月搜尋和 YouTube 各幾則：

```js
(async () => {
  const BASE = '{起點}', TODAY = '{今天}';
  const t0 = Date.now(), now = new Date(TODAY + 'T00:00:00Z'), iso = d => d.toISOString().slice(0, 10);
  const months = [];
  for (let i = 11; i >= 0; i--) {
    const s = new Date(Date.UTC(now.getUTCFullYear(), now.getUTCMonth() - i, 1));
    const e = i === 0 ? now : new Date(Date.UTC(s.getUTCFullYear(), s.getUTCMonth() + 1, 0));
    months.push([iso(s), iso(e)]);
  }
  const jobs = months.map(([s, e]) => ({ key: s.slice(0, 7), q: `&start-date=${s}&end-date=${e}` }));
  jobs.push({ key: 'ALL', q: '' });
  ['SEARCH', 'YOUTUBE'].forEach(p => jobs.push({ key: p, q: `&platform=${p}&start-date=${months[9][0]}&end-date=${iso(now)}` }));
  window.__gaDone = window.__gaDone || {};
  const done = window.__gaDone[BASE] = window.__gaDone[BASE] || {};
  const read = job => new Promise(res => {
    const f = document.createElement('iframe');
    f.style.cssText = 'position:fixed;left:-9999px;width:1200px;height:800px';
    f.src = BASE + job.q;
    document.body.appendChild(f);
    let n = 0;
    const iv = setInterval(() => {
      n++; let txt = '';
      try { txt = f.contentDocument.body.innerText; } catch (e) {}
      const m = txt.match(/(~?\s*[\d,]+)\s*則廣告/);
      if ((m && n > 4) || n > 16) { clearInterval(iv); f.remove(); if (m) done[job.key] = m[1].replace(/\s/g, ''); res(); }
    }, 500);
  });
  const todo = jobs.filter(j => !(j.key in done));
  for (let i = 0; i < todo.length && Date.now() - t0 < 16000; i += 3) { await Promise.all(todo.slice(i, i + 3).map(read)); await new Promise(r => setTimeout(r, 2500)); }
  const left = jobs.filter(j => !(j.key in done)).map(j => j.key);
  const num = v => v == null ? null : Number(String(v).replace(/[~,]/g, ''));
  const ap = v => v != null && String(v).startsWith('~');
  const mk = months.map(m => m[0].slice(0, 7));
  return JSON.stringify({
    base: BASE.split('?')[0] === '/' ? BASE.split('domain=')[1] : BASE.split('?')[0], stop: left.length ? 'time' : 'end', left,
    advertisers: [...new Set(document.body.innerText.match(/^.+(?=\n已驗證)/gm) || [])],
    labels: mk, monthly: mk.map(k => num(done[k])), monthlyApprox: mk.map(k => ap(done[k])),
    total: num(done.ALL), totalApprox: ap(done.ALL),
    search: num(done.SEARCH), searchApprox: ap(done.SEARCH), youtube: num(done.YOUTUBE), youtubeApprox: ap(done.YOUTUBE)
  });
})()
```

**回傳的 `stop` 是 `"time"` 時，代表這次沒讀完（`left` 列出還沒讀到的）：原封不動再執行一次**，已讀到的會留著，最多執行 6 次。執行時被工具中斷、沒拿到回傳值，等 10 秒再執行一次，不要重新整理頁面。6 次之後還在 `left` 裡的，那幾個值就是 `null`，照實填。

**Google 限制查詢次數時**：6 次之後還有月份留空，等 60 秒，再原封不動執行一次。頁面出現「請求過多」「Too Many Requests」或 429，就停手，不要再重試，越試會被限得越久。那幾格留 `null`，`note` 寫「Google 暫時限制查詢次數，某幾個月沒讀到，過一陣子重跑可補上」。

**被限流時頁面會說謊。** 剛才還開得了的廣告主頁或網域頁，突然顯示「找不到廣告主」「找不到廣告」「在您的區域找不到這個 ID」，這是被限流，不是真的沒有。等 60 秒再開。不要因為這個畫面就把數字填成 0 或改填「找不到」。

**不能執行 JavaScript 的話**：自己一個月一個月開網址（起點後面加 `&start-date=YYYY-MM-01&end-date=YYYY-MM-最後一天`，當月只到今天），每次等 5 秒讀「N 則廣告」。時間不夠就只讀最近 6 個月，前面的月份填 `null`。

**5. 檢查 0。** 有兩種 0 要核對：夾在有數字的月份中間的 0，以及**前面有數字、最近幾個月突然都是 0**（只核對最早變成 0 的那一個月）。做法：先等 10 秒，再單獨開那個月的網址（起點後面加日期條件），等 8 秒再讀一次。看到 429 或「請求過多」就不要再開，那一格照讀取程式的結果填，`note` 寫「沒能單獨核對」。頁面寫「0 則廣告」「找不到廣告」才算真的 0。

**6. 看最近在跑的搜尋廣告。** 第 4、5 步都做完才做這一步，因為它會把頁面換掉。開這個網址，等 5 秒：
```
https://adstransparency.google.com{起點}&platform=SEARCH
```
執行下面這段，**一個字都不要改**。它會展開廣告列表，挑最上面 6 則搜尋廣告（列表大致是最近放送的排在前面），把它們的畫面排成兩欄、編上 1 到 6：

```js
(async () => {
  const sleep = ms => new Promise(r => setTimeout(r, ms));
  await sleep(2000);
  const btn = [...document.querySelectorAll('div,span,button,a')].find(e => e.children.length < 3 && /^(See all ads|查看所有廣告|查看全部廣告|顯示所有廣告)$/i.test((e.innerText || '').trim()));
  if (btn) { ['pointerdown', 'mousedown', 'pointerup', 'mouseup', 'click'].forEach(t => btn.dispatchEvent(new MouseEvent(t, { bubbles: true }))); await sleep(4000); }
  const seen = new Set(), picks = [];
  for (const a of document.querySelectorAll('a[href*="/creative/"]')) {
    if (picks.length >= 6) break;
    const id = (a.getAttribute('href').match(/CR\d+/) || [''])[0];
    if (seen.has(id)) continue; seen.add(id);
    a.scrollIntoView(); await sleep(300);
    const img = [...a.querySelectorAll('img')].find(i => i.src.includes('simgad'));
    if (img) picks.push(img.src);
  }
  document.head.insertAdjacentHTML('beforeend', '<style>body > *:not(#sk){display:none!important}</style>');
  document.body.insertAdjacentHTML('afterbegin', '<div id="sk" style="display:grid;grid-template-columns:1fr 1fr;gap:10px;max-width:800px;padding:4px;background:#fff;font:bold 16px sans-serif">' +
    picks.map((s, i) => '<div><div>' + (i + 1) + '</div><img src="' + s + '" style="width:100%;display:block;border:1px solid #ccc"></div>').join('') + '</div>');
  window.scrollTo(0, 0); await sleep(2500);
  const loaded = [...document.querySelectorAll('#sk img')].filter(i => i.complete && i.naturalWidth > 0).length;
  return JSON.stringify({ shown: picks.length, loaded });
})()
```

接著截圖，往下捲再截一張，看完 6 則為止，通常兩張就夠。看圖寫下這個品牌搜尋廣告的主打，2 到 4 條，只寫圖上看得到的字，例如「標題主打某某品類領導品牌」「舊換新折 500、滿 800 免運」「附加連結推三條產品線」。有促銷字眼、主推的商品線或聯名，優先寫。

- 圖上是「500. That's an error」的那幾則跳過，不用重試。
- **回傳的 `loaded` 是 0**：圖片被這個瀏覽器擋掉了（有些瀏覽器會擋廣告圖片的網域），等也沒用。**不用截圖**，直接跳過這一步，`searchAds` 留空陣列，`gaps` 寫「這個瀏覽器擋掉了廣告圖片，看不到搜尋廣告的內容」。
- `loaded` 比 `shown` 少：只看載得出來的那幾則。
- 回傳的 `shown` 是 0（這個品牌沒有搜尋廣告，或列表沒載出來），或不能執行 JavaScript、不能截圖：這一步跳過，`searchAds` 留空陣列，`gaps` 寫「這次沒讀到搜尋廣告內容」。不要為了這一步耽誤報告。
- YouTube 廣告不用看，大多在這個瀏覽器裡畫不出來。

限制：
- **數字大時只有約數。** 頁面寫「~200」「~300」，代表量大到 Google 只給整百，畫面會畫成空心。兩家都是 ~200 的月份，不能說誰比較多。
- 則數是那段期間有曝光的廣告數，不是新上的數量，也不是花費。
- 平台篩選只涵蓋 2023 年 9 月之後的廣告。
- 近 3 個月的搜尋和 YouTube 則數**兩個都是約數**時，不能說偏哪個平台。同一則廣告可以同時算在兩個平台，兩個數字加起來會超過逐月的則數，這是正常的。
- 搜尋廣告的內容只抽最上面 6 則，不是全部，也不保證每則都是最近一天在跑。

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
2. **你的環境沒有對話內顯示功能，或它不接受這份範本**（只能用它自己的格式、會把範本內容改掉、或顯示不出來）：存成 `Google廣告秒查_{品牌}_{YYYY-MM-DD}.html`（兩個品牌就寫 `{我}_vs_{競品}`），在片段外面包上這層外殼，然後告訴老闆檔案位置，請他雙擊打開：
```text
<!doctype html>
<html lang="zh-Hant-TW"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1"><title>Google 廣告秒查報告</title>
<style>body{margin:0;background:#FCFAF2}@media print{body{background:#FFFFFF}}</style></head><body>
（填好的片段放這裡）
</body></html>
```
3. **也不能寫檔**：用下面的備案，在對話裡用文字回報。

### 存檔與 PDF

貼上版要存檔，就得把整份範本再寫一次，所以**預設不存**。報告顯示完之後，最後加一句：「要留一份的話，跟我說『存檔』。」

老闆說「存檔」時：把填好的片段包上第 2 種的外殼，存成 `Google廣告秒查_{品牌}_{YYYY-MM-DD}.html`（兩個品牌就寫 `{我}_vs_{競品}`），放在工作資料夾底下的 `Spektralab 報告` 資料夾（沒有就建立；老闆有指定位置就照他的）。能轉 PDF 就順便轉一份。存好後用一句話告訴他位置，**路徑要寫完整的絕對路徑**（從 `/Users/…` 或 `C:\…` 開始），讓他可以整段複製去開。不能寫檔就直接說這個環境存不了。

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
- `googleAds2`：`me`、`rival` 各一份，照第 4 步讀取程式回傳的 JSON 照抄：`advertisers`、`labels`、`monthly`、`monthlyApprox`、`total`、`totalApprox`、`search`、`searchApprox`、`youtube`、`youtubeApprox`（陣列整個照抄，不要刪減，沒讀到的維持 `null`）。`domain` 填第 2 步找到的網域（沒找到就空字串），`via` 填第 3 步決定的起點是哪一種：`"廣告主頁"`、`"網域"` 或 `"找不到"`。廣告主如果讀取程式沒抓到、但你在頁面上看到了，補進 `advertisers`。`searchAds` 填第 6 步看圖寫下的主打（字串陣列，2 到 4 條），沒讀到就留空陣列。圖表由範本自己畫。`note` 寫特殊狀況（找不到網域、有兩個以上像是品牌的網域、某幾個月 6 次都沒讀到），沒有就空字串。只查一個品牌時 `rival` 改成 `{}`。
- `observations`：從圖表和對照表看到的事實，3 到 5 條，每條要有月份或數字。例如「11 月才開始投，34 則裡幾乎全是 YouTube」「整年每月 40 到 90 則，9 月起拉高」「6 月起每月都是約 200 則，量大到 Google 只給約數」。兩家都是約數的月份不要比高低。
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
- 如果網域是猜的、有兩個以上像是品牌的網域，或廣告主看起來是代理商，特別提出來，提醒老闆核對。
- 最後補一句：這只是其中一個面向。同系列還有搜尋趨勢秒查（`spektralab-trends-free`）、Meta 廣告秒查（`spektralab-meta-ads-free`）、公司秒查（`spektralab-company-free`）、旺季秒查（`spektralab-season-free`）。

## 附錄：HTML 範本

```html
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<div id="cs-report">
<!--
  給 AI 的說明：這是固定範本，只改下面 report-data 這一段 JSON。
  不要改版面、不要加減區塊、不要改 style 和 script。
  數字欄位填數字；查不到的填 null，畫面會自動顯示「沒讀到」或「未查」。
  頁面給的是約數時，把該區塊的 approx 設成 true，圖上會標「約」並畫成空心。
  只有部分是約數時，approx 改寫成 {"me":[逐筆 true/false], "rival":[逐筆 true/false]}。
  只查一個品牌時，rival 整個留空物件 {}，畫面會自動只顯示一邊。
  full 預設 false，「這次查不到的」不會顯示；只有使用者明講要看全部時才改成 true。
-->
<script id="report-data" type="application/json">
{
  "title": "Google 廣告秒查",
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
  "googleAds2": {
    "note": "",
    "me": {
      "domain": "",
      "via": "",
      "advertisers": [],
      "labels": [],
      "monthly": [],
      "monthlyApprox": [],
      "total": null,
      "totalApprox": false,
      "search": null,
      "searchApprox": false,
      "youtube": null,
      "youtubeApprox": false,
      "searchAds": []
    },
    "rival": {
      "domain": "",
      "via": "",
      "advertisers": [],
      "labels": [],
      "monthly": [],
      "monthlyApprox": [],
      "total": null,
      "totalApprox": false,
      "search": null,
      "searchApprox": false,
      "youtube": null,
      "youtubeApprox": false,
      "searchAds": []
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

<section class="card" id="cs-sec-google2">
  <h2>過去 12 個月的 Google 廣告</h2>
  <div id="cs-c-google2"></div>
  <p class="note" id="cs-google2-note"></p>
</section>

<section class="card" id="cs-sec-verdict">
  <h2>一句話結論</h2>
  <div class="verdict" id="cs-verdict"></div>
</section>

<section class="card" id="cs-sec-gstats">
  <h2 id="cs-gstats-title">廣告對照</h2>
  <table>
    <thead id="cs-gstats-head"></thead>
    <tbody id="cs-gstats"></tbody>
  </table>
  <p class="note" id="cs-gstats-note"></p>
</section>

<section class="card" id="cs-sec-observations">
  <h2>從走勢看到的</h2>
  <ul id="cs-observations"></ul>
</section>

<section class="card" id="cs-sec-gads">
  <h2>最近在跑的搜尋廣告</h2>
  <div class="grid"><dl id="cs-ga-me"></dl><dl id="cs-ga-rival"></dl></div>
  <p class="note">從 Google 搜尋廣告列表最上面 6 則的畫面歸納，只寫看得到的字。這是抽樣，不是全部。</p>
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

<p class="foot">這份報告只用公開資料。看得到Google 廣告則數，看不到銷量，也看不到廣告花費。</p>
<p class="foot">這裡看的是市場上的熱度。自己店裡的訂單賺不賺、廣告花得值不值得，Spektralab 可以幫你算：<a href="https://spektralab.io/" target="_blank" rel="noopener">spektralab.io →</a></p>
<p class="foot">Spektralab Google 廣告秒查 v4（2026-12-04）</p>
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

  function pickApprox(a, side, j){
    if (a && typeof a === 'object' && !Array.isArray(a)){ var arr = a[side]; return Array.isArray(arr) ? !!arr[j] : !!arr; }
    return !!a;
  }
  function barChart(el, labels, a, b, approx, aria){
    labels = labels || []; a = a || []; b = two ? (b || []) : [];
    if (!labels.length){ empty(el); return; }
    var W = 560, H = 250, L = 38, R = 8, T = two ? 44 : 24, B = 28;
    var max = niceMax(Math.max.apply(null, a.concat(b).filter(num).concat([10])));
    function y(v){ return T + (H - T - B) * (1 - v / max); }
    var n = labels.length, slot = (W - L - R) / n, bw = Math.min(44, slot * (two ? 0.3 : 0.45));
    var g = '<svg viewBox="0 0 ' + W + ' ' + H + '" role="img" aria-label="' + esc(aria) + '">' + axis(W, L, R, max, y);
    labels.forEach(function(l, i){
      var cx = L + slot * (i + 0.5);
      g += '<text x="' + cx + '" y="' + (H - 8) + '" font-size="11" text-anchor="middle" fill="' + FAINT + '">' + esc(l) + '</text>';
      var sides = two ? [[a[i], C1, 'me', cx - bw - 2], [b[i], C2, 'rival', cx + 2]] : [[a[i], C1, 'me', cx - bw / 2]];
      sides.forEach(function(s){
        var v = s[0], bx = s[3];
        if (num(v)){
          var top = y(v), h = (H - B) - top, ap = pickApprox(approx, s[2], i) && v > 0;
          if (h > 0) g += ap
            ? '<rect x="' + (bx + 1) + '" y="' + (top + 1) + '" width="' + (bw - 2) + '" height="' + Math.max(h - 1, 1) + '" fill="#FFFFFF" stroke="' + s[1] + '" stroke-width="2"/>'
            : '<rect x="' + bx + '" y="' + top + '" width="' + bw + '" height="' + h + '" fill="' + s[1] + '"/>';
          g += '<text x="' + (bx + bw / 2) + '" y="' + (top - 6) + '" font-size="12" font-weight="700" text-anchor="middle" fill="' + INK + '">' + (ap ? '約 ' : '') + v + '</text>';
        } else {
          g += '<text x="' + (bx + bw / 2) + '" y="' + (H - B - 6) + '" font-size="11" text-anchor="middle" fill="' + FAINT + '">未查</text>';
        }
      });
    });
    if (two){
      g += '<rect x="' + L + '" y="2" width="10" height="10" fill="' + C1 + '"/><text x="' + (L + 14) + '" y="11" font-size="11" fill="' + INK + '">' + esc(me) + '</text>';
      var off = L + 26 + me.length * 12;
      g += '<rect x="' + off + '" y="2" width="10" height="10" fill="' + C2 + '"/><text x="' + (off + 14) + '" y="11" font-size="11" fill="' + INK + '">' + esc(rv) + '</text>';
    }
    el.innerHTML = g + '</svg>';
  }

  var G2 = D.googleAds2;
  if (G2){
    G2.me = G2.me || {}; G2.rival = G2.rival || {};
    var gl = (G2.me.labels && G2.me.labels.length ? G2.me.labels : (G2.rival.labels || []));
    var glab = gl.map(function(l, i){ var y = l.slice(0, 4), m = +l.slice(5, 7); return (i === 0 || m === 1) ? (y.slice(2) + '/' + m) : (m + '月'); });
    barChart($('cs-c-google2'), glab, G2.me.monthly, G2.rival.monthly,
      { me: G2.me.monthlyApprox || [], rival: G2.rival.monthlyApprox || [] }, 'Google 廣告逐月則數長条圖'.replace('条', '條'));
    $('cs-google2-note').textContent = '每根柱子是那個月在台灣有曝光的廣告則數（搜尋、YouTube、多媒體都算），當月只算到查詢日。空心是約數：量大時 Google 只給整百。' + ((G2.me.via === '廣告主頁' || G2.rival.via === '廣告主頁') ? '從廣告主頁查的品牌，算的是那家公司名義投的全部廣告；從網域查的品牌，只算連到那個網域的廣告。' : '這裡只算連到這個網域的廣告，品牌把人導去蝦皮、momo 這類通路的廣告不在裡面。') + (G2.note ? ' ' + G2.note : '');
    function gv(v, a){ return num(v) ? ((a ? '約 ' : '') + v + ' 則') : '沒讀到'; }
    var rowsG = [
      ['品牌的網域', function(s){ return s.domain || '沒找到'; }],
      ['下面的數字查的是', function(s){ return s.via === '廣告主頁' ? '這家公司名義投的全部廣告' : s.via === '網域' ? '連到這個網域的廣告' : (s.via || '—'); }],
      ['廣告主', function(s){ return (s.advertisers && s.advertisers.length) ? s.advertisers.join('、') : '沒讀到'; }],
      ['不限時間', function(s){ return gv(s.total, s.totalApprox); }],
      ['近 3 個月 搜尋', function(s){ return gv(s.search, s.searchApprox); }],
      ['近 3 個月 YouTube', function(s){ return gv(s.youtube, s.youtubeApprox); }]
    ];
    $('cs-gstats-head').innerHTML = '<tr><th>項目</th><th>' + sw(C1) + esc(me) + '</th>' + (two ? '<th>' + sw(C2) + esc(rv) + '</th>' : '') + '</tr>';
    $('cs-gstats').innerHTML = rowsG.map(function(r){
      return '<tr><td class="k">' + r[0] + '</td><td class="v">' + esc(r[1](G2.me)) + '</td>' + (two ? '<td class="v">' + esc(r[1](G2.rival)) + '</td>' : '') + '</tr>';
    }).join('');
    if (!two) $('cs-gstats-title').textContent = '廣告概況';
    var obsG = document.querySelector('#cs-sec-observations h2'); if (obsG) obsG.textContent = '從廣告看到的';
    $('cs-gstats-note').textContent = '廣告主是 Google 驗證過的公司名稱，可能是品牌自己，也可能是代理商或經銷商，也可能是網紅或媒體公司，常見的情況是合作影片拿來投放。則數不是花費。';
    var gaBlock = function(el, label, color, arr){
      el.innerHTML = '<dt class="who">' + sw(color) + esc(label) + '</dt>' +
        ((arr && arr.length) ? arr.map(function(s, i){ return '<dt>' + (i + 1) + '</dt><dd>' + esc(s) + '</dd>'; }).join('') : '<dt></dt><dd>沒讀到</dd>');
    };
    if ((G2.me.searchAds && G2.me.searchAds.length) || (two && G2.rival.searchAds && G2.rival.searchAds.length)) {
      gaBlock($('cs-ga-me'), me, C1, G2.me.searchAds);
      if (two) gaBlock($('cs-ga-rival'), rv, C2, G2.rival.searchAds); else hide('cs-ga-rival');
    } else hide('cs-sec-gads');
  } else { hide('cs-sec-google2'); hide('cs-sec-gstats'); hide('cs-sec-gads'); }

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
