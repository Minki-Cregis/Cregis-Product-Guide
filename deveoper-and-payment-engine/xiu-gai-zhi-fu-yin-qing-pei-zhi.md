# 修改支付引擎配置

## 支付幣種及結算配置



### **添加支付幣種**



1.  用戶可於客戶端修改支付及結算幣種。

    <figure><img src="../../.gitbook/assets/image (331).png" alt=""><figcaption></figcaption></figure>



2.  點擊「添加支付幣種」，使用者可選擇新的支付幣種及設定結算幣種，系統會顯示相應的交易手續費率。最後選擇結算用的錢包及地址。

    <figure><img src="../../.gitbook/assets/image (332).png" alt=""><figcaption></figcaption></figure>



3.  進行身份驗證

    <figure><img src="../../.gitbook/assets/image (333).png" alt=""><figcaption></figcaption></figure>



4.  驗證成功後，幣種會添加到列表。

    <figure><img src="../../.gitbook/assets/image (334).png" alt=""><figcaption></figcaption></figure>



### **批量修改結算設定**



1.  當支付引擎持有至少一種支付幣種後，用戶可於「批量修改結算設定」批量修改結算錢包及地址。

    <figure><img src="../../.gitbook/assets/image (335).png" alt=""><figcaption></figcaption></figure>



2.  點擊後即可按各種幣種，修改結算錢包及地址，完成後點擊確認，驗證後即可。

    <figure><img src="../../.gitbook/assets/image (336).png" alt=""><figcaption></figcaption></figure>



## 訂單處理配置（僅 API V1 用戶）



建議：升級至[支付引擎最新的 API V2 版](https://developer-cn.cregis.com/api-reference/request-apis/payment/payment-engine-create)，於 API 進行「超額支付」及「部分支付」邏輯。



1.  如接受所有的「超額支付」或「部分支付」，可在客戶端於「超額支付訂單」及「部分支付訂單」選擇「接受」。

    <figure><img src="../../.gitbook/assets/image (337).png" alt=""><figcaption></figcaption></figure>



2.  如對「超額支付」或「部分支付」設定上下限，可在客戶端於「支付準確度設置」選擇「新增訂單幣種」，然後對「訂單幣種」設定相對的「超額支付」或「部分支付」的容忍上下限。（如付款人使用其他「支付幣種」，系統會實時進行匯率換算）

    <figure><img src="../../.gitbook/assets/image (837).png" alt=""><figcaption></figcaption></figure>





## 商戶資訊配置



1.  對於收銀台顯示的商戶資訊（如名稱，Logo等），可在「設置」的「商戶信息」欄進行修改。

    <figure><img src="../../.gitbook/assets/image (836).png" alt=""><figcaption></figcaption></figure>



## 通知設定



1.  用戶可自行設置項目的通知，選項包括以下。如有需要，點擊開啟即可。

    1. 異常回調：系統自動回調失敗時
    2. 啟用／禁用項目：當系統啟用或禁用項目時
    3. 重置API Key：重置項目API Key時

    <figure><img src="../../.gitbook/assets/image (378).png" alt=""><figcaption></figcaption></figure>



2.  如需通知多人，可在「編輯」選擇相關的團隊成員。

    <figure><img src="../../.gitbook/assets/image (379).png" alt=""><figcaption></figcaption></figure>



