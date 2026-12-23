---
description: 本章會逐步說明如何創建項目、設定權限、提幣外部驗證、API 對接及通知設定。
---

# 開始使用

1. 創建項目（建議由業務負責人或指定代表完成項目創建）<br>
   1.  創建項目：若您尚無任何項目，可從 WaaS 落地頁直接創建；若已擁有 WaaS 項目，可在項目下拉清單中點擊「創建項目」。

       <figure><img src="../../../.gitbook/assets/image (1354).png" alt=""><figcaption></figcaption></figure>

       <figure><img src="../../../.gitbook/assets/image (1355).png" alt=""><figcaption></figcaption></figure>


   2.  輸入項目名稱

       <figure><img src="../../../.gitbook/assets/image (1356).png" alt=""><figcaption></figcaption></figure>


   3.  開啟「收款方式」開關，並選擇「訂單模式」

       <figure><img src="../../../.gitbook/assets/image (1357).png" alt=""><figcaption></figcaption></figure>


   4.  若您想使用 Cregis 內建收銀台頁面，強烈建議填寫商戶名稱及商戶標誌，讓您的客戶進入收銀台時能認出您的品牌。若留空，收銀台頁面仍可使用，但不會顯示任何名稱或標誌。您亦可稍後在「設定」的「商戶資料」頁面更改。

       <figure><img src="../../../.gitbook/assets/image (1358).png" alt=""><figcaption></figcaption></figure>


   5.  若您期望不只收款，還需要提幣，可一併開啟「提幣」開關並選擇提幣錢包。請注意：一旦啟用，該項目即可提交 API 提幣請求。此 API 請求是錢包簽名前的提幣流程步驟。

       <figure><img src="../../../.gitbook/assets/image (1359).png" alt=""><figcaption></figcaption></figure>


   6.  點擊「創建」，並繼續前往「收款及轉賬」頁面。

       <figure><img src="../../../.gitbook/assets/image (1360).png" alt=""><figcaption></figcaption></figure>


   7.  最後一步是設定收款的轉賬地址：針對每個想收款的支付幣種，選擇其中一個轉賬錢包及其錢包地址。完成此處的幣種設定後，該支付幣種才可開始收款。您之後可隨時回到「設定」中的「收款及轉賬」頁面更改。

       <figure><img src="../../../.gitbook/assets/image (1361).png" alt=""><figcaption></figcaption></figure>


   8.  您可以為不同團隊成員指派不同角色及權限。下表為 WaaS 訂單模式專屬的權限\
       \
       \- 允許退款及異常支付單轉賬：允許處理退款及異常支付單的轉賬\
       \
       \- 編輯轉賬設定：允許設定轉賬錢包及錢包地址\
       \
       適用於 WaaS 訂單模式及 WaaS 子地址模式的通用權限，請參閱[團隊角色頁面](https://support.cregis.com/cregis-wallet-guide/zh-tw/accountmanagement/permission)。<br>

       <figure><img src="../../../.gitbook/assets/image (1362).png" alt=""><figcaption></figcaption></figure>


   9.  提幣外部驗證：您可啟用外部驗證以加強安全性。請參閱[詳細資訊](https://support.cregis.com/cregis-wallet-guide/zh-tw/deveoper-and-payment-engine/manual/payout-external-verification)。

       <figure><img src="../../../.gitbook/assets/image (1363).png" alt=""><figcaption></figcaption></figure>


2. 對接指引（適用於指定開發團隊）<br>
   1.  取得對接密匙 - 前往「設定」下的「開發者」頁面，找出對接所需的項目 ID、API Key 及 Base URL。以項目 ID 作為 API 請求中的 pid 參數；依照[簽名指南](https://developers.cregis.com/zh/waas-authentication/)，使用 API Key 生成 sign 參數；並以 Base URL + Path（例如 https://t-abcdefgh.cregis.dev + /api/v1/create\_order）作為 API 請求端點。請注意：切勿輕易向他人透露項目的 API Key，以免造成資產損失。

       <figure><img src="../../../.gitbook/assets/image (1364).png" alt=""><figcaption></figcaption></figure>


   2.  將請求 IP 加入白名單：請求 API 前，您必須先將請求 API 裝置的 IP 地址加入 IP 白名單以確保安全；否則 API 會回傳錯誤。您可在「IP 白名單」中點擊「創建群組」、輸入 IP 地址、點擊「儲存」，然後完成授權驗證。

       <figure><img src="../../../.gitbook/assets/image (1365).png" alt=""><figcaption></figcaption></figure>


   3.  開始對接：設定完成後，開發團隊即可使用「創建訂單」請求創建訂單、取得相關資料並展示給付款方完成付款。詳情請參閱第 3 部分「付款方介面」，了解如何向付款方展示資料。開發團隊亦可使用「查詢訂單」查閱歷史訂單及該訂單的最新狀態。此外，Cregis 系統會透過回調訊息，就訂單、退款及異常支付的不同狀態作即時更新。

       <figure><img src="../../../.gitbook/assets/image (1295).png" alt=""><figcaption></figcaption></figure>


3. 通知設定<br>
   1.  「通知」頁面：您可在「設定」下的「通知」頁面設定項目的通知規則。共有 4 種類型的通知：\
       \
       i. 回調異常（客戶端內通知）: 當回調無法送達回調網址時\
       \
       ii. 啟用／停用項目（客戶端內通知＋電郵）: 當商戶在「設定」下的「開發者」頁面啟用或停用項目時\
       \
       iii. 重設 API Key（客戶端內通知＋電郵）：當商戶在「設定」下的「開發者」頁面點擊並確認重設 API Key 時\
       \
       iv. 團隊餘額不足以扣除服務費（客戶端內通知＋電郵）：當服務費總額大於團隊餘額時\
       \
       v. 異常支付通知（電子郵件）：當收到異常支付時

       <figure><img src="../../../.gitbook/assets/image (1366).png" alt=""><figcaption></figcaption></figure>


   2.  啟用或停用：您可透過開關啟用或停用每項通知。

       <figure><img src="../../../.gitbook/assets/image (1367).png" alt=""><figcaption></figcaption></figure>


   3.  選擇接收人：您可點擊「編輯」，勾選需接收通知的指定團隊成員。

       <figure><img src="../../../.gitbook/assets/image (1368).png" alt=""><figcaption></figcaption></figure>

       \
       \
       <br>
