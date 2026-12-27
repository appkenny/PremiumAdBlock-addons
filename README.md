# PremiumAdBlock-addons

PremiumAdBlock 的外掛檔。App 每天最多檢查一次這裡的版本，有新版會通知，按下才會更新。

| 檔案 | 用途 |
| --- | --- |
| [`guardian-18plus.json`](guardian-18plus.json) | 18+ 守門員：擋成人網站，並過濾搜尋結果 |
| [`activity-log.json`](activity-log.json) | 背景活動與攔截紀錄：找出背景偷偷運作的 App 並讓它休眠。需要 v5.11.0 以上，休眠需要 v5.12.0 以上 |
| [`hide-ip.pab`](hide-ip.pab) | 隱藏 IP：流量經過 WireGuard 伺服器，廣告照擋。要匯入的是這個檔案 |
| [`hide-ip.json`](hide-ip.json) | 隱藏 IP 的版本資訊，供 App 檢查更新 |

`.json` 只有規則與設定，不含程式碼。`.pab` 含連線程式，App 會核對簽章，不符就拒絕。需要 PremiumAdBlock v5.10.0 以上。請勿把 WireGuard 設定檔（`.conf`）放到這裡，裡面有私鑰。
