# 支付鏈結（收銀台）

Cregis 在 API 接口返回行業標準的收銀台，供商戶給付款人進行支付。商戶可在網站付款頁，跳轉到收銀台，支付完成後自動返回網頁。減少商戶對支付系統所需的開發和人力成本。

### 收銀台支付流程



1.  在收銀台，付款人可選擇其一加密支付進行支付。如訂單幣種與支付幣種不同，系統按實時匯率自動進行換算。（商戶也可在 API 的 [`tokens`](https://developer-cn.cregis.com/api-reference/request-apis/payment/payment-engine-create) 進行限制支付幣種）

    <div align="left"><figure><img src="../../.gitbook/assets/螢幕截圖 2025-11-07 下午4.39.58.png" alt="" width="375"><figcaption></figcaption></figure></div>



2.  付款人也可在收銀台查看訂單信息，包括訂單金額、訂單號、商品內容等

    <div align="left"><figure><img src="../../.gitbook/assets/螢幕截圖 2025-11-07 下午4.39.48.png" alt="" width="375"><figcaption></figcaption></figure></div>



3.  當選擇支付幣種後，付款人將需選舉支付網路。

    <div align="left"><figure><img src="../../.gitbook/assets/螢幕截圖 2025-11-07 下午4.40.04.png" alt="" width="375"><figcaption></figcaption></figure></div>



4.  選擇完成後，系統將生成支付地址和二維碼，付款人可複製地址或掃碼完成支付。

    <div align="left"><figure><img src="../../.gitbook/assets/螢幕截圖 2025-11-07 下午4.45.11.png" alt="" width="375"><figcaption></figcaption></figure></div>



5.  付款人也可選擇第三方錢包進行掃碼付款。掃碼後，第三方錢包將自動錄入幣種、網絡和金額，方便付款人直接確認。

    <div align="left"><figure><img src="../../.gitbook/assets/螢幕截圖 2025-11-07 下午4.46.39.png" alt="" width="375"><figcaption></figcaption></figure></div>



6.  付款成功後，頁面將跳到完成支付頁面，5 秒後將自動返回到商家網站（在 API 提供的 [`success_url`](https://developer-cn.cregis.com/api-reference/request-apis/payment/payment-engine-create) 字段）。如訂單在付款後為[其他狀態](https://support.cregis.com/cregis-wallet-guide/zh-tw/payment_engine/introduction)，完成支付頁面也會提示原因及系統自動進入相對的流程如發送補款、部分退款或全額退款電郵等。

    <div align="left"><figure><img src="../../.gitbook/assets/螢幕截圖 2025-11-07 下午4.56.34 (1).png" alt="" width="375"><figcaption></figcaption></figure></div>



7.  若用戶未在訂單有效期內完成支付，訂單將自動失效。付款人按「返回」，將回到在 API 提交的 [`cancel_url`](https://developer-cn.cregis.com/api-reference/request-apis/payment/payment-engine-create)。

    <div align="left"><figure><img src="../../.gitbook/assets/螢幕截圖 2025-11-07 下午5.11.53.png" alt="" width="375"><figcaption></figcaption></figure></div>

