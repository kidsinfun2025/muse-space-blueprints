# 台股美股追蹤空間藍圖（Taiwan & US Stock Tracker Blueprint）

藍圖版本：2026-12-25（初版）
版本指紋：`69560c83`

這份藍圖說明如何建置一個台股與美股的個人投資追蹤看板：持股總覽（股數與成本由使用者自填，不連券商帳戶）、自選股清單、個股卡、大盤指數列、匯率列與財報行事曆，另含以機構研究框架運作的推薦股票模組（評等、目標價、進場參考區間與停利停損參考）與賣出建議模組（針對持股與自選股的減碼／出清訊號與停損紀律）。建置依據為同資料夾的編號附檔，內容涵蓋問卷與需求技能、資料模型與功能規格、推薦與賣出方法論、維護排程、撰寫標準與驗證清單。

建置交接說明：這份主檔的附檔清單列出各附檔的連結與核對雜湊，建置流程依清單逐份取得附檔原文並核對 SHA-256 後，照附檔內容進行。建置前先逐題問完製作前問卷（含「要不要學習製作技能」），問卷細節見 01 附檔。

## 附檔清單

本藍圖由主檔與編號附檔組成，附檔內容為建置依據，下表列出各附檔的主題與核對雜湊。

| 附檔 | 內容 | SHA-256 |
|---|---|---|
| [01-updates.md](https://raw.githubusercontent.com/<owner>/<repo>/main/taiwan-us-stock-tracker/01-updates.md) | 本次更新（2026-12-25 初版）、製作前先詢問使用者（情境式問卷，單卡三步精靈）、製作時用到的技能（需求技能清單、開工前先詢問是否學習、指紋確認流程） | `0bf3cb5571d3cea931e007803eda864f9713312b0f8afe45a6f3362f75477be1` |
| [02-data-model.md](https://raw.githubusercontent.com/<owner>/<repo>/main/taiwan-us-stock-tracker/02-data-model.md) | 資料模型、功能規格、推薦方法論（機構研究框架：評等、目標價推導、論點與催化劑、風險分級與組合視角、買賣點）、賣出建議方法論（六類觸發、動作分級、紀律一覽）、免責與呈現原則、Actions 清單 | `7ce3d7959cd91a7f8cad1061ba132f50f2d30559b6863ab7a651ba98f5ad5b4b` |
| [03-schedules.md](https://raw.githubusercontent.com/<owner>/<repo>/main/taiwan-us-stock-tracker/03-schedules.md) | 維護排程總表（每日收盤更新、每週來源健康檢查、每週推薦與賣出更新、提醒排程僅在使用者啟用時才建）、實跑播種硬規則 | `e954e4e00593f320a0625b208d4a329db11956a8cb5fbad47bf652c4fa61296d` |
| [04-standards.md](https://raw.githubusercontent.com/<owner>/<repo>/main/taiwan-us-stock-tracker/04-standards.md) | 版本指紋與更新檢查標準（硬門檻）、假完成防呆清單、實作注意事項（資料來源、時區、幣別、紅綠慣例、清單分頁與載入模式硬門檻） | `798224785bfddd0cbd5d3d0fb9eb598773af39344c67400eba7506a1d4840b83` |
| [05-empty-start.md](https://raw.githubusercontent.com/<owner>/<repo>/main/taiwan-us-stock-tracker/05-empty-start.md) | 空起始狀態、如何更新既有空間（更新檢查強制流程）、去識別化要求、驗證清單 | `f0cc798247e37969ad01b81aee86f2b1d66f8bd16ee2fd0f0125a8b337407db2` |

指紋計算方式：依主檔 README.md、01 至 05 附檔順序串接全文計算 SHA-256，計算時把主檔指紋欄位視為佔位字串（8 個底線字元），取前 8 碼。附檔 SHA-256 為各附檔全文雜湊，可逐檔驗證讀到的內容是否完整。
