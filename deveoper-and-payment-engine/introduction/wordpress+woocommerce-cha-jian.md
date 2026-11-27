# WordPress+WooCommerce 插件

## 簡介



**什麼是 WordPress 及 WooCommerce?**

WordPress 是全球最受歡迎的網站管理系統之一。它是一個開源平台，讓任何人都可以在不需要大量技術知識的情況下創建和管理網站。WooCommerce 是一個免費的 WordPress 電商插件，可以將您的 WordPress 網站轉變為功能完整的網上商店。關鍵區別在於 WordPress 是通用的網站創建平台，而 WooCommerce 專門為電商設計，運行在 WordPress 之上。



**什麼是 Cregis Payment 於 WooCommerce?**

Cregis Payment 於 WooCommerce 是一個將 Cregis 加密貨幣的支付網關整合到您的 WooCommerce 商店的插件。此整合可以讓您的客戶使用加密貨幣（包括 USDT、USDC、BTC、SOL、ETH、TRX 和 BNB）支付產品費用。

安裝和配置完成後，插件會自動處理加密貨幣收款，將其轉換為您偏好的結算貨幣，實時管理訂單狀態，並為您的客戶提供無縫的結帳體驗。該插件還包括處理加密貨幣支付場景常見的問題，例如超額支付和部分付款。

無需編寫代碼 – 只需安裝插件，輸入您的 Cregis 帳號信息，您的商店即可接受加密貨幣支付。



## 啟用要求



在設置 Cregis Payment 之前，請確保您已準備好以下項目：

* 運行 5.0 或更高版本的 WordPress 網站，並已安裝和啟用 WooCommerce 插件（3.0 或更高版本）。
* 您應該在 WooCommerce 商店中至少創建了一個產品。
* 您的網站已安裝 SSL 證書以啟用 HTTPS，這是加密貨幣交易必需的安全要求。
* Cregis 商戶帳號，您可以按照下一部分的商家設置指南創建。



## 商家設置指南



1. 從[新手入門](https://support.cregis.com/cregis-wallet-guide/zh-tw/gettingstarted/download)下載 Cregis 客戶端並創建您的商戶帳號。成功創建後，請按照[創建支付引擎](https://support.cregis.com/cregis-wallet-guide/zh-tw/payment_engine/creation)部分提供的每一步指南完成完整的帳號設置。這包括結算錢包配置、API 生成以及選擇您接收的加密貨幣幣種。<br>
2.  一個關鍵步驟是將您的電商平台的伺服器 IP 地址添加到 Cregis 入口網站的 IP 白名單中。如果您的伺服器 IP 地址是靜態，您可以在 Cregis Payment 設定中複製您的 IP 地址。然後在 Cregis 客戶端導航到 設置 > IP白名單，添加您的伺服器 IP 地址，並保存更改。如果沒有正確的 IP 白名單設置，來自您商店的 API 請求將被拒絕。

    <figure><img src="../../.gitbook/assets/image (1144).png" alt=""><figcaption></figcaption></figure>

    <figure><img src="../../.gitbook/assets/image (1139).png" alt=""><figcaption></figcaption></figure>



## 安裝和配置插件



1.  登錄您的 WordPress 管理後台，導航到 外掛程式 > 新增外掛程式。搜索「Cregis Payment for WooCommerce」並查找由 cregisproduct 創建的插件。點擊 現在安裝，然後點擊 啟用 完成安裝。<br>

    <figure><img src="../../.gitbook/assets/image (1141).png" alt=""><figcaption></figcaption></figure>



2.  安裝後，您將在左側菜單中看到 Cregis Payment。點擊訪問配置頁面。您需要從 Cregis 客戶端複製 3 個信息：基礎 URL、項目 ID 和 API 密鑰。這些都可以在 Cregis 客戶端的設置中找到。在插件中貼上這些值，然後點擊 儲存設定。<br>

    <figure><img src="../../.gitbook/assets/image (1146).png" alt=""><figcaption></figcaption></figure>

    <figure><img src="../../.gitbook/assets/image (1147).png" alt=""><figcaption></figcaption></figure>



3. 設置所需信息後，您的電商平台上銷售的產品將可自動接受加密貨幣支付。<br>
   1.  訂單金額基於您的 WooCommerce 商店貨幣設置，您可以在 WooCommerce > 設定 > 貨幣選項 > 貨幣 找到。（請確保您的貨幣是我們支持的貨幣，您可以在[此處](https://developers.cregis.com/zh/payment-engine-supported-currencies/)查閱）

       <figure><img src="../../.gitbook/assets/image (1148).png" alt=""><figcaption></figcaption></figure>


   2.  產品價格是每個產品單獨設置，置於 商品 > 所有商品 > \[選擇產品] > 特價。

       <figure><img src="../../.gitbook/assets/image (1149).png" alt=""><figcaption></figcaption></figure>


   3. 如果您的商店貨幣是 USD 且列出的貨幣是與 USD 掛鉤的穩定幣，匯率將為 1:1。否則，您的產品標價與付款人選擇的加密貨幣匯率將基於 CoinMarketCap 的實時匯率。<br>
   4. 付款人的電郵會在結帳時自動提交，並將用於處理超額支付和少額支付的情況。<br>
   5.  付款人可用的支付貨幣取決於您在 Cregis 客戶端配置了哪些加密貨幣。

       <figure><img src="../../.gitbook/assets/image (1136).png" alt=""><figcaption></figcaption></figure>


   6.  在 Web3 支付中，經常會遇到超額支付或部分支付的情況。您可以選擇「接受所有不足額付款」來接受所有少付款，並選擇「接受所有超額付款」來接受所有多付款。或者，您可以在插件設置中使用百分比配置容忍差，以控制您接受的上限和下限。例如，如果您在 100 美元的訂單上設置 2% 的少額支付容差和 5% 的超額支付容差，您將接受 98 美元到 105 美元之間的支付。

       <figure><img src="../../.gitbook/assets/image (1151).png" alt=""><figcaption></figcaption></figure>


   7.  每個支付默認有 60 分鐘的有效時間。您可以根據需要調整此設置，最短為 10 分鐘，最長為 1440 分鐘（24 小時）。

       <figure><img src="../../.gitbook/assets/image (1152).png" alt=""><figcaption></figcaption></figure>



## 結帳流程與庫存影響



1.  在您電商平台的結帳頁面中，支付選項中將提供一個名為「Cregis Payment」的選項。付款人可以選擇此選項並點擊 下單購買。請注意，如果在庫存中配置了產品數量（產品 > 所有商品 > 選擇一個產品 > 商品資料資料 > 庫存 > 數量），當付款人點擊「下單購買」按鈕時，它將根據購物車中的數量自動扣除。

    <figure><img src="../../.gitbook/assets/image (1153).png" alt=""><figcaption></figcaption></figure>



2. 支付鏈結是支付的行業標準界面。付款人可以選擇他們偏好的加密貨幣，並按照介面完成支付。有關結帳的詳細流程，可參考[支付鏈結（收銀台）](https://support.cregis.com/cregis-wallet-guide/zh-tw/payment_engine/checkout_page)部分。\
   ![](<../../.gitbook/assets/image (1137).png>)<br>
3. 在支付鏈結完成支付後，將重定向到您的訂單狀態頁面。請注意，根據不同的支付狀態，訂單狀態也會有所不同，可參下下表。

<table><thead><tr><th width="153.4140625">支付狀態</th><th width="130.03125">訂單狀態</th><th>後續操作</th></tr></thead><tbody><tr><td>全額支付</td><td>已完成</td><td>無需操作。</td></tr><tr><td>部分支付</td><td>待處理</td><td>付款人將在訂單狀態頁面看到跳窗，並收到電郵通知，需在 7 天內完成補款。更多信息：<a href="https://support.cregis.com/cregis-wallet-guide/zh-tw/payment_engine/introduction#bu-kuan-liu-cheng">補款流程</a>。</td></tr><tr><td>超額支付</td><td>待處理</td><td>付款人將在訂單狀態頁面看到跳窗，並收到電郵通知，需在 7 天內完成部分退款。更多信息：<a href="https://support.cregis.com/cregis-wallet-guide/zh-tw/payment_engine/introduction#bu-fen-tui-kuan-liu-cheng">部分退款流程</a>。</td></tr><tr><td>支付超時</td><td>已取消</td><td>無需操作。</td></tr></tbody></table>

<figure><img src="../../.gitbook/assets/image (1142).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (1143).png" alt=""><figcaption></figcaption></figure>



4. 如果付款人完成全額退款或付款人未在有效時間內完成支付，庫存將自動補貨。
