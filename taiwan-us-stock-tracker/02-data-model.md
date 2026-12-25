# 台股美股追蹤空間藍圖附檔：02-data-model.md

> 本檔是主檔 README.md 的必讀附檔（資料模型、功能規格、推薦與賣出建議方法論、Actions 清單）。缺讀本檔視同未讀完藍圖。

## 資料模型

### settings（設定，單筆）

| 欄位 | 型別 | 說明 |
|---|---|---|
| language | string | 介面語言（問卷選定，如 zh-TW） |
| theme | string | 主題：dark（深色金融）／light／自訂色碼 |
| devicePriority | string | mobile／desktop |
| updateFrequency | string | daily／weekly／manual |
| colorConvention | string | tw（紅漲綠跌）／us（綠漲紅跌）／auto（依市場） |
| showFx | boolean | 是否顯示 USD/TWD 匯率列 |
| showEarningsCalendar | boolean | 是否顯示財報行事曆 |
| alertsEnabled | boolean | 漲跌提醒開關（預設 false） |
| alertThresholdPct | number | 漲跌提醒門檻（預設 5，%） |
| holdingsShowCost | boolean | 持股是否含成本與損益欄位 |
| recoEnabled | boolean | 推薦清單開關（預設依問卷，★ 啟用） |
| recoStyle | string | 推薦風格：growth／value／balanced（★） |
| recoFrequency | string | 推薦更新頻率（★ weekly） |
| recoStopLossPct | number | 推薦卡停損參考比例（★ 8，%） |
| levelAlertEnabled | boolean | 買賣點與停損價觸及通知開關（★ false） |
| sellStopLossPct | number | 賣出建議成本停損比例（★ 10，%） |
| sellTrailingPct | number | 賣出建議移動停利回落比例（★ 15，%） |
| sellScanFrequency | string | 賣出建議掃描頻率（★ weekly） |
| recoStaleDays | number | 推薦/賣出數據過期門檻天數（預設 7） |
| blueprintVersion | string | 已套用藍圖版本（日期＋短雜湊） |

### holdings（持股，使用者自填）

| 欄位 | 型別 | 說明 |
|---|---|---|
| symbol | string | 代號（台股 4 碼、美股英文字母） |
| market | string | TW／US |
| name | string | 名稱（抓取帶入，使用者可改） |
| shares | number | 股數（使用者自填） |
| costPerShare | number（可空） | 單位成本（使用者自填；holdingsShowCost=false 時不使用） |
| currency | string | TWD／USD（依市場） |
| note | string | 備註（使用者自填） |
| sortOrder | number | 排序 |

市值與未實現損益是計算值，不存欄位：市值＝股數×最新價；未實現損益＝（最新價−成本）×股數。空間不連券商帳戶，股數與成本永遠以使用者自填為準，抓取流程不得覆寫這兩欄。

### watchlist（自選股）

| 欄位 | 型別 | 說明 |
|---|---|---|
| symbol / market / name | string | 同 holdings |
| addedAt | string | 加入時間 |
| sortOrder | number | 排序 |

### quote_snapshots（報價快照，每日更新寫入）

| 欄位 | 型別 | 說明 |
|---|---|---|
| symbol / market | string | 代號與市場 |
| dataDate | string | 資料所屬交易日（非抓取日） |
| price / prevClose | number | 收盤價／前收盤 |
| change / changePct | number | 漲跌與漲跌幅（%） |
| week52High / week52Low | number | 52 週區間 |
| peRatio | number（可空） | 本益比（來源無此欄時留空，不估算） |
| nextEarningsDate | string（可空） | 下一財報日 |
| fetchedAt | string | 抓取時間 |
| source | string | 來源標示（如 Yahoo Finance） |
| stale | boolean | 本輪抓取失敗、沿用舊資料時為 true |

唯一鍵：（symbol, dataDate）。重跑同一輪以更新覆蓋，不新增重複列（冪等）。

### index_snapshots / fx_snapshots（指數與匯率快照）

指數固定五檔：台股加權（^TWII）、S&P 500（^GSPC）、Nasdaq（^IXIC）、道瓊（^DJI）、費城半導體（^SOX）。欄位同 quote_snapshots 的價格組。匯率一筆：pair=USD/TWD、rate、dataDate、fetchedAt、source、stale。

### recommendation_runs / recommendation_cards（推薦清單）

recommendation_runs：一輪一行——runDate、market（TW／US）、style、weights（本輪評分權重 JSON）、universeNote（本輪篩選範圍說明）。

recommendation_cards：一檔一行——

| 欄位 | 型別 | 說明 |
|---|---|---|
| runId / symbol / market / name | — | 所屬輪次與標的 |
| price / changePct | number | 現價與日漲跌（引用 quote_snapshots） |
| rating | string | 評等：Overweight（清單只收此級） |
| prevRating / ratingDirection | string | 上次評等與變動方向（升／降／維持／新進） |
| targetPrice | number | 目標價 |
| targetMethods | string | 目標價推導：至少兩種方法交叉（倍數法採用的倍數與獲利預估年度、校準方法與數值），逐項寫明，不只給結論數字 |
| thesis | string | 投資論點 3–5 句 |
| catalysts | string[] | 未來 6–12 個月催化劑（財報、法說、產業事件、政策） |
| thesisBreakers | string[] | 論點失效條件（出現即降評或剔除） |
| reasons | string[] | 推薦理由 ≥3 點，逐點對應可查證數據並標來源 |
| risks | string[] | 主要風險 ≥1 點 |
| riskLevel | string | 風險等級：低／中／高 |
| beta / rangePct | number（可空） | 波動參考（Beta 或 52 週振幅） |
| buyZoneLow / buyZoneHigh | number | 進場參考區間（買點）上下緣 |
| buyZoneBasis | string | 買點依據類型（技術面／估值面／分析師共識）＋推導說明與數據日期 |
| buyZoneStatus | string | 已在參考區間內／現價高於參考區間，適合等待／低於區間下緣（附一句原因查核提示） |
| takeProfitPrice / takeProfitBasis | number / string | 目標價（停利參考）與依據（共識目標價或技術壓力區） |
| stopLossPrice | number | 停損參考價（＝進場參考區間下緣 ×（1 − recoStopLossPct%）） |
| exitNote | string | 觸發條件式描述（如「站上目標價且量能轉弱時分批停利」），不寫保證語句 |
| sources / dataDate | string | 數據來源與資料日期 |
| stale | boolean | dataDate 距今超過 recoStaleDays 時 true，卡片標「資料已過期」 |

### recommendation_history（推薦歷史與紀律紀錄）

| 欄位 | 說明 |
|---|---|
| symbol / market | 標的 |
| eventType | 剔除／評等調整／目標價調整／買點觸及／賣點觸及 |
| eventDate | 日期 |
| detail | 剔除原因，或調整的原值→新值與理由，或觸及的價位與當時價格 |
| priceAtEvent | 事件當時價格（供事後回顧命中／未命中） |

被剔除的股票、評等與目標價的每次調整、買賣點觸及與否，都寫入本表，不刪除。

### sell_signals / sell_history（賣出建議）

sell_signals：一檔一行——symbol、market、name、price（現價）、action（Hold／Trim／Exit）、triggers（觸發原因陣列，每點含 type 與說明，type 限方法論六類）、sellZoneOrStop（參考賣出區間或停損價＋推導依據）、inactionRisk（若不處理的風險說明）、sources、dataDate、stale（同推薦規則）。

sell_discipline（賣出紀律一覽，計算檢視不另存表）：由 holdings 即時計算每檔的 stopLossPrice（成本 ×（1 − sellStopLossPct%），有成本時）與 trailingStopPrice（波段高點 ×（1 − sellTrailingPct%），波段高點取持有期間快照最高價）。

sell_history：日期、symbol、當時 action、觸發原因摘要、當時價格、使用者採納與否（使用者回報後補記，未回報留空不臆測）、事後價格查核欄位（供避損紀錄回顧）。

### fetch_runs（抓取與更新紀錄）

runAt、kind（daily／weekly-reco／health-check／manual）、fetchedCount、writtenCount、skippedCount、sourceStatus（ok／partial／failed）、note。每次實跑都寫一筆，是完成證據的一部分。

## 功能規格

### 看板首頁

- 頂部大盤指數列：五檔指數的最新價與日漲跌；其下匯率列（showFx 時）顯示 USD/TWD。
- 每個區塊標示資料日期、資料時間與來源；stale 的區塊加「資料未更新」標記並顯示上次成功時間，不靜默顯示舊值裝新值。
- 持股總覽摘要（總市值，台股與美股分開加總；showFx 時另顯示換算台幣參考總額並標明是換算值）、今日漲跌最佳／最差各一檔。
- 推薦清單摘要（有啟用時）：兩份清單各顯示檔數與本週異動數，點入清單頁。
- 賣出紀律摘要：有持股觸及或接近停損／移動停利防線時顯示警示筆數（只是頁面標示，通知另由 levelAlertEnabled 控制）。

### 持股總覽

- 表格欄位：代號、名稱、股數、成本（holdingsShowCost 時）、最新價、日漲跌、市值、未實現損益（holdingsShowCost 時）。
- 新增／編輯／刪除持股：代號與市場必填，股數與成本由使用者輸入；存檔後下一輪更新帶入報價。
- 合計列：台股與美股分開；換算總額標明匯率與日期。

### 自選股清單

- 可增刪代號；每列顯示最新價、日漲跌、52 週區間位置；點入個股卡。

### 個股卡

- 最新價、日漲跌、52 週區間（以位置條呈現）、本益比等估值指標（來源有才顯示，無則標「來源未提供」不留假數字）、下一財報日、資料日期與來源。
- 若該檔在推薦清單或賣出建議中，卡上互相連結到對應卡片，訊號一致不打架（見方法論連動規則）。

### 財報行事曆

- 彙總持股＋自選股未來 30 天的 nextEarningsDate，依日期排序，標市場與距今天數；日期來自 quote_snapshots，來源未提供者不列入並在頁尾註明筆數。

### 推薦清單（recoEnabled 時）

- 台股、美股各一份清單，預設各 3–5 檔，只收評等 Overweight 的標的。
- 推薦卡版面順序（機構研究摘要口吻：先結論、後依據、數字帶來源）：評等與目標價 → 投資論點（thesis）→ 催化劑 → 推薦理由（逐點附數據與來源）→ 進場參考區間與狀態 → 目標價（停利參考）／停損參考與觸發條件 → 主要風險與論點失效條件 → 風險等級與波動參考 → 數據來源與資料日期 → 免責字樣。
- 清單頁頂部固定區塊：績效揭露（清單成立以來報酬 vs 對應大盤指數，台股清單比台股加權、美股清單比 S&P 500，附起算日期與計算口徑一句話）與組合視角摘要（產業集中度、台美比例、單一題材曝險，見方法論）。
- stale 的卡整卡加「資料已過期」標記，不因過期自動下架，但每週更新必須刷新或剔除並留紀錄。

### 賣出建議清單

- 掃描對象只限持股與自選股，不掃全市場。每張賣出建議卡欄位：代號與名稱、現價、建議動作（Hold／Trim／Exit）、觸發原因（逐點列，每點標類型）、參考賣出區間或停損價（標推導依據）、若不處理的風險說明、數據來源與日期、免責字樣。
- Hold 也要出卡或列入清單列，讓使用者看得出「掃過了、目前不用動」，不是只列要賣的。
- 賣出紀律區塊（清單頁固定）：表格列出每檔持股的成本停損價、移動停利價、現價與距離防線百分比；已觸及者整列標紅字「已觸及」。

### 提醒

- 漲跌提醒：alertsEnabled 時，每日更新後檢查持股＋自選股，單日漲跌絕對值超過 alertThresholdPct 才通知，同檔同日不重複通知。
- 價位觸及通知：levelAlertEnabled 時，檢查推薦卡的進場參考區間、目標價、停損參考，以及持股的成本停損價與移動停利價，觸及寫入歷史並通知；關閉時只寫歷史與頁面標示，不通知。
- 兩種提醒分開開關、分開計算；預設全部關閉。

### 資料狀態

- 設定頁或狀態區顯示：最近一輪 fetch_runs（時間、kind、抓到/寫入/略過筆數、來源狀態）、來源失效說明、已套用藍圖版本。
- 完成度面板：逐項實際量測（功能存在且可操作才 true），含「介面語言」「實跑播種」「推薦模組」「賣出建議模組」等項，任一 false 紅字標示。

## 推薦方法論（機構研究框架）

以機構研究經理人的紀律寫死在本節：先有可驗證的論點與數字，才有評等；所有數字必須能回到公開來源。

### 篩選與評分

- 候選池：該市場主要指數成分股與成交量達門檻的上市股（範圍寫進 run 的 universeNote，逐輪一致，不逐輪換口徑）。
- 評分四面向（均衡 ★ 預設權重）：成長 30%（營收與 EPS 年增率、未來一季共識成長）、估值 25%（本益比相對同業與自身歷史區間位置）、分析師共識 25%（評等分布、共識目標價隱含空間）、動能 20%（近 3–6 個月相對大盤強弱、均線位置）。
- 風格調整：成長型→成長 40%／動能 25%／估值 15%／共識 20%；價值型→估值 40%／共識 25%／成長 20%／動能 15%。權重寫進 run 紀錄，換權重視同換口徑，績效揭露要註明。
- 每週重新評分：分數跌出收錄門檻、或觸發論點失效條件、或評等被降至 Neutral 以下者剔除；剔除寫入 recommendation_history（原因必填），新進者補足至目標檔數（3–5 檔），不足額時寧缺勿湊，run 紀錄註明實際檔數。

### 評等制度

- 三級評等：加碼 Overweight／中立 Neutral／減碼 Underweight，定義相對對應大盤未來 6–12 個月預期表現。推薦清單只收 Overweight。
- 每檔附上次評等與變動方向；評等調整（升/降）一律寫入歷史（日期、原值、新值、理由）。

### 目標價推導

- 至少兩種方法交叉：倍數法為主（本益比或 EV/EBITDA，寫明採用倍數、對照組（同業或自身歷史區間）、獲利預估年度與預估值來源），DCF 或分析師共識目標價為輔做校準；兩法差距過大（例如 >25%）時取保守值並在 targetMethods 註明差距與取捨。
- 只給數字不給推導的目標價不合格，驗證清單逐卡抽查 targetMethods。

### 論點結構（Thesis）

- 每檔 3–5 句投資論點：為什麼是這家公司、市場可能低估了什麼、預期差在哪。
- 催化劑清單：未來 6–12 個月可驗證的事件（財報、法說、產品/產能、產業事件、政策），附預估時點。
- 論點失效條件（thesis breakers）：具體可判定的條件（例如「連續兩季營收年增轉負」「關鍵客戶訂單取消」），每週評分時逐項檢查，觸發即降評或剔除並留紀錄。

### 風險分級與組合視角

- 每檔標風險等級（低／中／高，依波動與基本面不確定性）與波動參考（Beta 或 52 週振幅）。
- 清單層級組合檢查（每週更新時做，結果寫進清單頁摘要）：單一產業佔清單比重、台股與美股檔數比例、單一題材（例如同一供應鏈題材）曝險檔數；超過自訂上限（預設：單一產業 ≤ 60%、單一題材 ≤ 2 檔）時，次一輪優先以同分其他產業標的替換，並在 run 紀錄註明調整。

### 紀律：調整紀錄與績效揭露

- 評等、目標價、買賣點的每次調整都寫入 recommendation_history，不覆寫舊值。
- 績效揭露是清單頁固定區塊（不是想起來才放）：清單成立以來、每檔進榜以來與整體清單的價格變化 vs 對應大盤，命中與未命中都列；賣出建議的避損紀錄（建議後標的的最大回落幅度）一併納入同一區塊（見賣出方法論）。

### 買賣點（進場參考區間／目標價／停損參考）

- **進場參考區間（買點）**：必含參考區間與推導依據，依據限三類可查證來源——①技術面：近 3–6 個月支撐區、50／200 日均線位置；②估值面：本益比回到自身歷史區間或同業區間下緣的對應價位；③分析師共識：共識目標價區間下緣。每個買點標明用哪一類依據與數據日期。
- 狀態標示：現價在區間內標「已在參考區間內」；高於區間標「現價高於參考區間，適合等待」；低於下緣標「低於區間下緣」並提示先查核是否有基本面變化，不直接寫成更便宜可買。
- **目標價（停利參考）**：與評等目標價連動（同一數字、同一推導），或技術面壓力區，標依據；**停損參考**：進場參考區間下緣 ×（1 − recoStopLossPct%），★ 預設 −8%。
- 出場寫法一律條件式（例如「站上目標價且量能轉弱時分批停利」「跌破停損參考且收盤確認時出場」），禁止保證獲利、保證成交類語句。
- 買賣點每週隨推薦清單一起重算；觸及（價格進入買點區間、觸及目標價或停損參考）寫入歷史供回顧，命中／未命中都留；是否通知由 levelAlertEnabled 控制（★ 關閉）。

## 賣出建議方法論

### 掃描與動作分級

- 掃描對象：持股＋自選股全數，頻率依 sellScanFrequency（★ 每週，與推薦清單同批更新）。
- 動作三級：續抱 Hold（無觸發或僅輕微警訊）／減碼 Trim（單一中度觸發，或多個輕度觸發疊加）／出清 Exit（論點失效、停損紀律觸發，或多個中度觸發疊加）。分級判準寫死在本節，掃描結果與判準對照寫進卡片觸發原因，不用感覺給動作。

### 觸發原因類型（限六類，逐點標類型）

1. **論點失效**：原買入理由消失——財報連續不如預期（連續兩季低於共識或公司展望下修）、關鍵客戶或題材落空、管理層負面事件（財測大幅下修、治理爭議經公開來源證實者）。
2. **估值過熱**：本益比高於自身歷史區間上緣，或相對同業明顯溢價且成長率跟不上（溢價幅度與成長差距要寫數字）。
3. **技術面轉弱**：跌破 200 日均線或關鍵支撐，且量能放大（量能比較基準寫明，如近 20 日均量）。
4. **停損紀律**：自成本回落達 sellStopLossPct（★ −10%），或自波段高點回落達 sellTrailingPct（★ 15%，移動停利）。此類觸發直接給 Exit（成本停損）或 Trim 起跳（移動停利），不因其他理由看好而豁免，只能由使用者自行決定不採納並留紀錄。
5. **基本面警訊**：營收年增轉負、毛利率連續兩季下滑、負債比明顯上升或營業現金流轉負（逐點附期別與數字）。
6. **組合風險**：單一持股佔總市值比重過高（預設 >30% 提示、>40% 列觸發），或與其他持股同題材曝險集中（同題材合計 >50%）。

### 與推薦模組連動

- 同一檔在推薦方法論評等被降為 Underweight 時，自動進賣出建議評估並在卡上標明連動來源。
- 在推薦清單被剔除且使用者持有（在 holdings 中）時，個股卡與賣出清單要提示「已自推薦清單剔除，請對照賣出建議」，兩邊訊號以較保守者呈現，不互相矛盾。

### 歷史與避損揭露

- 每次掃描的建議寫入 sell_history（日期、動作、原因摘要、當時價格）；使用者回報有無採納後補記，事後以價格查核欄位記錄其後走勢（例如建議後 30/90 日變化與期間最大回落）。
- 績效揭露區塊納入賣出建議避損紀錄：列出 Exit/Trim 建議後標的的最大回落幅度，同時列出建議後反而上漲的案例（未命中），不只報避開下跌的（避免倖存者偏差）。

## 免責與呈現原則（硬性）

- 每張推薦卡、推薦清單頁、每張賣出建議卡與賣出紀律區塊，固定顯示：「本清單為公開數據整理，非投資建議，投資決策與風險由使用者自負」。
- 每張含買賣點的卡片另固定顯示：「買賣點是依公開數據推導的參考區間，非保證成交價或獲利承諾，非投資建議」。
- 理由、觸發原因與推導只能引用可查證的公開數據並標來源與日期；來源沒有的數字不寫、不估算、不捏造。
- 數據過期（超過 recoStaleDays）時卡片標「資料已過期」，不得靜默呈現為最新。

## Actions 清單

空間至少提供這些 actions：

- `listHoldings`／`addHolding`／`updateHolding`／`deleteHolding`：持股 CRUD（add/update 只接受使用者輸入的股數與成本）。
- `listWatchlist`／`addWatchSymbol`／`removeWatchSymbol`：自選股增刪。
- `getDashboard`：彙總指數列、匯率、持股摘要、行事曆、推薦摘要、紀律摘要與資料狀態（一次回傳首頁所需，含 stale 標記）。
- `getStockCard`：個股卡（報價、估值、財報日，及連動的推薦卡/賣出建議摘要）。
- `refreshQuotes`：跑一輪每日更新（抓指數、匯率、持股＋自選報價與財報日，寫快照與 fetch_runs，回傳抓到/寫入/略過筆數）。
- `runWeeklyReview`：跑一輪每週更新（重新評分產生推薦清單與換股紀錄、重算買賣點、賣出掃描、績效揭露更新，寫 fetch_runs）；recoEnabled=false 時只做賣出掃描與揭露更新。
- `getRecommendations`：兩份推薦清單＋績效揭露＋組合視角摘要。
- `getSellSignals`：賣出建議清單＋賣出紀律一覽。
- `getEarningsCalendar`：未來 30 天財報日彙總。
- `getSettings`／`updateSettings`：讀寫設定（提醒與賣出比例等只能由使用者改，更新流程不得自行更動門檻）。
- `getStatus`：最近 fetch_runs 與來源狀態、已套用藍圖版本。
