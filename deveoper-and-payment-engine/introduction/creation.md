# 創建支付引擎

1.  從選單點擊「支付引擎」

    <figure><img src="../../.gitbook/assets/image (757).png" alt=""><figcaption></figcaption></figure>



2.  點擊後，先填寫「項目名稱」及「行業」相關資訊

    <figure><img src="../../.gitbook/assets/image (321).png" alt=""><figcaption></figcaption></figure>



3.  然後設定商戶資訊，包括用於收銀台顯示的商戶名稱及品牌

    <figure><img src="../../.gitbook/assets/image (322).png" alt=""><figcaption></figcaption></figure>



4.  選擇支付引擎的支付幣種及在工具提示(?)會提示該鏈所支援的最低支付數量

    <figure><img src="../../.gitbook/assets/image (323).png" alt=""><figcaption></figcaption></figure>



5.  設定結算的幣種，結算幣種需按照支付幣種獨立進行配置。（如沒有「錢包地址」配置，可在[此教學](https://support.cregis.com/cregis-wallet-guide/zh-tw/wallet_and_transaction/token_management)新增幣種及地址）

    <figure><img src="../../.gitbook/assets/image (324).png" alt=""><figcaption></figcaption></figure>



6.  如未配置也可以點擊「繼續」，稍後再配置，但會有視窗彈出提醒。若支付幣種未完成結算配置，將會停留在「已支付」狀態，直到結算配置完成，系統才會自動發起結算。（後續修改配置可參考[此手冊分頁](https://support.cregis.com/cregis-wallet-guide/zh-tw/payment_engine/zhi-fu-yin-qing-pei-zhi)）

    <figure><img src="../../.gitbook/assets/image (325).png" alt=""><figcaption></figcaption></figure>



7.  完成配置後，驗證交易密碼。

    <figure><img src="../../.gitbook/assets/image (326).png" alt=""><figcaption></figcaption></figure>



8.  然後驗證谷歌驗證碼

    <figure><img src="../../.gitbook/assets/image (327).png" alt=""><figcaption></figcaption></figure>



9.  完成後進入支付引擎頁面，可以點選設定查看相關API存取資訊\
    <mark style="color:green;">**注意：不要輕易將項目 API 金鑰洩漏給他人，否則可能會導致資產損失。**</mark>

    <figure><img src="../../.gitbook/assets/image (329).png" alt=""><figcaption></figcaption></figure>



10. 在調用 API 前，請先在 IP 白名單添加調用 API 該設備的 IP 以確保安全，否則 API 將返回錯誤。設定可在「IP白名單」中，點擊「建立群組」，輸入 IP 位址並點擊「儲存」，然後進行身份驗證即可。

    <figure><img src="../../.gitbook/assets/image (376).png" alt=""><figcaption></figcaption></figure>



11. 完成配置後，支付引擎即可使用，技術文檔請參考[此開發文件](https://developer-cn.cregis.com/api-reference/request-apis/payment/payment-engine-create)。<br>





