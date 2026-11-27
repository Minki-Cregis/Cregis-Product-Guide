# 交易加速及取消

當交易因礦工費太低而無法完成交易時，用戶可以進行加速或取消交易的操作，請注意此功能只針對<mark style="color:green;">**BTC及ETH系列**</mark>的加密貨幣。

<figure><img src="../../.gitbook/assets/image (1027).png" alt=""><figcaption></figcaption></figure>

## ETH系列

### 交易加速

在待確認的交易內點擊「加速」。

<figure><img src="../../.gitbook/assets/image (1028).png" alt=""><figcaption></figcaption></figure>

點擊後如果該代幣有大於一條待確認交易，會彈出交易加速列表頁面，請根據 Nonce 從小到大依次操作，點擊「加速」；如果該代幣只有一條待確認交易，則跳過該步驟。

<figure><img src="../../.gitbook/assets/image (1029).png" alt=""><figcaption></figcaption></figure>

點擊「加速」後會展開交易詳情，同時提供加速礦工費的選項，點擊後可以選擇不同的礦工費選項，用戶也可以自定義礦工費。

<figure><img src="../../.gitbook/assets/image (1030).png" alt=""><figcaption></figcaption></figure>

自定義的礦工費設置分為高級模式及普通模式

* **高級模式**：採用了 <mark style="color:green;">**EIP-1559 協議**</mark>，這種模式利用新的費用計算方式，使得交易的確認速度更快，同時在理論上相較於普通模式減少礦工費用。在高級模式中，用戶可以自定義 <mark style="color:green;">**Max Fee**</mark>（最大費用）和 <mark style="color:green;">**Max Priority Fee**</mark>（優先費用），以達到精確控制，確保交易優先進行。這種模式特別適合需要高優先級確認且希望節省費用的用戶。
* **普通模式**：基於傳統的礦工費結構，用戶可以設置 <mark style="color:green;">**Gas Price**</mark> 和 <mark style="color:green;">**Gas Limit**</mark> 來決定交易費用。此模式漸漸被 EIP-1559 協議取代，但仍適合對新模式不熟悉或希望保持傳統費用設置的用戶。

<figure><img src="../../.gitbook/assets/image (1031).png" alt=""><figcaption></figcaption></figure>

設置完成後確認並進行身份認證。認證完成後可見「加速中」的標籤

<figure><img src="../../.gitbook/assets/image (1032).png" alt=""><figcaption></figcaption></figure>

加速完成后可看到已加速的标签。![](<../../.gitbook/assets/image (1033).png>)

### 交易取消

於待確認的交易內點擊「取消」

<figure><img src="../../.gitbook/assets/image (1034).png" alt=""><figcaption></figcaption></figure>

點擊後如果該代幣有大於一條待確認交易，會彈出交易取消列表頁面，請根據 Nonce 從小到大依次操作，點擊「取消」；如果該代幣只有一條待確認交易，則跳過該步驟。

<figure><img src="../../.gitbook/assets/image (1035).png" alt=""><figcaption></figcaption></figure>

點擊「取消」後會展開交易詳情，同時有取消礦工費的選項，點開可選擇不同的礦工費選項，用戶也可以自定義礦工費。由於取消交易是重發一條金額為$0的交易，因此這裡的發送金額顯示為0。

<figure><img src="../../.gitbook/assets/image (1036).png" alt=""><figcaption></figcaption></figure>

設置完成後進行身份驗證。成功取消後用戶界面上會看到兩條交易記錄，金額為0的那條是取消交易的記錄，而前一條記錄則會有「已取消」的標籤。

## BTC系列

### 交易加速

於待確認的交易內點擊「加速」

<figure><img src="../../.gitbook/assets/image (682).png" alt=""><figcaption></figcaption></figure>

點擊後會有交易詳情展開，同時有加速礦工費的選項，點開可選擇不同的礦工費選項，用戶亦可以自定義礦工費。

<figure><img src="../../.gitbook/assets/image (683).png" alt=""><figcaption></figcaption></figure>

自定義礦工費可以讓用戶設定Gas Price及Gas Limit，系統亦會自動估算礦工費作參考。

<figure><img src="../../.gitbook/assets/image (684).png" alt=""><figcaption></figcaption></figure>

設定完成後按確定並進行身份認證。

<figure><img src="../../.gitbook/assets/image (685).png" alt=""><figcaption></figcaption></figure>

認證成功後便可以看到「加速中」的標籤，如等待時間過久用戶亦可選擇再加速調礦工費。

<figure><img src="../../.gitbook/assets/image (690).png" alt=""><figcaption></figcaption></figure>

加速完成後可看到已加速的標籤<img src="../../.gitbook/assets/image (693).png" alt="" data-size="line">。

<figure><img src="../../.gitbook/assets/image (691).png" alt=""><figcaption></figcaption></figure>

### 交易取消

於待確認的交易內點擊「取消」。

<figure><img src="../../.gitbook/assets/image (686).png" alt=""><figcaption></figcaption></figure>

點擊後會有交易詳情展開，同時有取消礦工費的選項，點開可選擇不同的礦工費選項，用戶亦可以自定義礦工費。\
由於BTC取消交易是通過手續費替換（Replace-by-fee，RBF）的方式，發送一筆與之前相同（UTXO）的交易，因此這裡的<mark style="color:green;">**金額顯示為0**</mark>。

<figure><img src="../../.gitbook/assets/image (687).png" alt=""><figcaption></figcaption></figure>

設置完成後可進行身份認證。成功取消後用戶介面上會看到兩條交易記錄，金額為0的那條是取消請求的交易記錄，而前一條記錄則會有「已取消」的標籤。![](<../../.gitbook/assets/image (1037).png>)
