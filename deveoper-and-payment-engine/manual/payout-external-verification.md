# 提幣外部驗證

提幣外部驗證用於在提幣申請（錢包提幣和子地址提幣）進入Cregis審批流程前，增加一層由客户業務系統控制的審核環節。

開啓該功能後，當用户發起提幣申請時，系統不會立即執行提幣審批/簽名，而是先將提幣申請通過回調接口發送至客户配置的外部驗證系統。客户可結合自身的業務規則、風控策略或審批流程對提幣申請進行審核，並將審核結果返回至 Cregis。

Cregis將根據審核結果繼續處理提幣申請：

* 審核通過（ok）：繼續執行後續提幣流程。
* 審核拒絕（deny）：終止本次提幣申請，不再進行簽名和鏈上廣播。

通過提幣外部驗證，企業可將 Cregis WaaS 與內部審批、風控或合規系統集成，實現提幣業務的自定義審核流程，進一步提升資金安全性和風險管控能力。

## **開啓提幣外部驗證**

登錄Cregis 客户端進入WaaS項目 > 設置 > 回調設置頁面，點擊提幣外部驗證「開啓」按鈕

<figure><img src="../../.gitbook/assets/image (1200).png" alt=""><figcaption></figcaption></figure>

彈出開啓提幣外部驗證提示彈窗，點擊「確定」按鈕

<figure><img src="../../.gitbook/assets/image (1201).png" alt=""><figcaption></figcaption></figure>

進入配置回調URL頁面，輸入或粘貼要接收提幣回調的URL，然後點擊「測試連接」按鈕

<figure><img src="../../.gitbook/assets/image (1202).png" alt=""><figcaption></figcaption></figure>

系統將會嘗試與您的URL地址進行通信測試，測試成功則提示“測試成功，伺服器響應正常。”，然後點擊「確定」按鈕

<figure><img src="../../.gitbook/assets/image (1203).png" alt=""><figcaption></figcaption></figure>

完成身份驗證，則開啓成功

<figure><img src="../../.gitbook/assets/image (1204).png" alt=""><figcaption></figcaption></figure>

## **修改回調URL**

登錄Cregis 客户端進入WaaS項目 > 設置 > 回調設置頁面，點擊提幣外部驗證「編輯」按鈕

<figure><img src="../../.gitbook/assets/image (1206).png" alt=""><figcaption></figcaption></figure>

進入配置回調URL頁面，輸入或粘貼要修改的回調URL，然後點擊「測試連接」按鈕

<figure><img src="../../.gitbook/assets/image (1207).png" alt=""><figcaption></figcaption></figure>

系統將會嘗試與您的URL地址進行通信測試，測試成功則提示“測試成功，伺服器響應正常。”，然後點擊「確定」按鈕

<figure><img src="../../.gitbook/assets/image (1208).png" alt=""><figcaption></figcaption></figure>

完成身份驗證，點擊「確定」按鈕，修改成功

<figure><img src="../../.gitbook/assets/image (1209).png" alt=""><figcaption></figcaption></figure>

## **關閉提幣外部驗證**

登錄Cregis 客户端進入WaaS項目 > 設置 > 回調設置頁面，點擊提幣外部驗證「關閉」按鈕

<figure><img src="../../.gitbook/assets/image (1210).png" alt=""><figcaption></figcaption></figure>

彈出關閉提幣外部驗證提示彈窗，點擊「確定」按鈕

<figure><img src="../../.gitbook/assets/image (1211).png" alt=""><figcaption></figcaption></figure>

完成身份驗證，點擊「確定」按鈕，關閉成功

<figure><img src="../../.gitbook/assets/image (1212).png" alt=""><figcaption></figcaption></figure>
