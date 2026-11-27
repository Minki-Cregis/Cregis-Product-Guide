# 交易記錄

此頁面提供完整的錢包交易記錄查詢，涵蓋團隊錢包及Waas項目交易，支援企業清晰查閱所有明細。您可根據需要進行篩選，並將數據導出為Excel文件，便於對帳或處理其他財務任務。

## **查看記錄明細**

用戶可點擊記錄以查看相應的記錄明細。

<figure><img src="../../.gitbook/assets/image (1024).png" alt=""><figcaption></figcaption></figure>

點擊後會有視窗彈出，展示此交易的詳細記錄。

<figure><img src="../../.gitbook/assets/image (1025).png" alt=""><figcaption></figcaption></figure>

## **更改數據時區**

用戶可以點擊交易時間，更改當前數據展示的時區，導出數據時亦會按照當前選擇的時區導出。

<figure><img src="../../.gitbook/assets/image (1026).png" alt=""><figcaption></figcaption></figure>

## **導出交易記錄**

點擊右上角導出按鈕，即可選擇導出的日期。請注意，目前導出的日期範圍不可超過12個月，導出的數據會按當前所選擇的時區進行調整。

<figure><img src="../../.gitbook/assets/image (1044).png" alt=""><figcaption></figcaption></figure>

\
點擊“導出”後，系統將開始準備文件，處理時間取決於數據量大小。完成後，您可在“導出歷史”中下載。您還可以在該處查看並下載團隊其他成員的歷史導出文件。

請注意：導出的文件為壓縮包。由於技術原因，目前“並行轉賬”類別的交易（通過打包技術上鏈）會共用同一個交易哈希。因此，這些交易的詳細明細將單獨生成，並保存在壓縮包內一個名字含有“batch”的文件中。

<figure><img src="../../.gitbook/assets/image (1045).png" alt=""><figcaption></figcaption></figure>

## **交易類型說明**

<table><thead><tr><th width="177.203125">交易類型</th><th>收支類型</th><th width="356.62109375">定義</th><th width="390.859375">觸發場景</th></tr></thead><tbody><tr><td>錢包人工轉出</td><td>轉出</td><td>由客戶端發起的錢包出款</td><td>從錢包點擊發送、團隊成員發起付款申請、通過鏈上交易進行的充值(團隊、加密卡)</td></tr><tr><td>API申請轉出</td><td>轉出</td><td>由API請求的轉出申請</td><td>API申請發送的交易，包含所有主地址及地址轉出</td></tr><tr><td>歸集轉出</td><td>轉出</td><td>項目子地址歸集出款</td><td>項目歸集時觸發由子地址轉出、API觸發歸集（每次同時出現轉出及轉入）</td></tr><tr><td>歸集轉入</td><td>轉入</td><td>項目歸集轉入至錢包</td><td>項目歸集時觸發由子地址轉入錢包、API觸發歸集（每次同時出現轉出及轉入）</td></tr><tr><td>礦工費(歸集)轉出</td><td>轉出</td><td>主錢包出款用於支付歸集礦工費的資金</td><td>歸集需要支付礦工費時（每次同時出現轉出及轉入）</td></tr><tr><td>礦工費(歸集)轉入</td><td>轉入</td><td>項目子地址收到用於支付歸集礦工費的資金</td><td>歸集需要支付礦工費時（每次同時出現轉出及轉入）</td></tr><tr><td>普通轉入</td><td>轉入</td><td>地址收到資金轉入時</td><td>包含所有主地址及子地址收款</td></tr><tr><td>並行轉出</td><td>轉出</td><td>交易用打包形式轉出的交易（由於現時無法拆分，先歸成一個交易類型）</td><td>用戶同時有多條相同系列的交易以打包形式上鏈</td></tr></tbody></table>
