---
description: 本章說明 Cregis 客戶端在 WaaS 訂單模式下的各類記錄頁面。除另有說明外，每個記錄頁面均支援相同的核心操作。
---

# 核心記錄

1. 訂單記錄 - 當「建立訂單」API 回傳有效資料時，即會建立一筆記錄。<br>
   1.  訂單記錄：如需查看訂單記錄，請在 WaaS 訂單模式下點擊「訂單記錄」。

       <figure><img src="../../../.gitbook/assets/image (1376).png" alt=""><figcaption></figcaption></figure>


   2.  查看詳情：您可以點擊該筆記錄查看訂單詳情包括訂單資訊及相關的付款、退款與轉賬資訊。

       <figure><img src="../../../.gitbook/assets/image (1377).png" alt=""><figcaption></figcaption></figure>


   3.  篩選：使用右上角的「篩選」圖示篩選訂單記錄（例如按狀態、幣種或創建時間）。

       <figure><img src="../../../.gitbook/assets/image (1378).png" alt=""><figcaption></figcaption></figure>


   4.  時區：點擊表頭顯示的時區，即可切換顯示時區。

       <figure><img src="../../../.gitbook/assets/image (1380).png" alt=""><figcaption></figcaption></figure>


   5.  導出：使用右上角的「導出」圖示導出訂單記錄。導出結果按步驟 3 所設的條件篩選，時區則跟隨步驟 4。

       <figure><img src="../../../.gitbook/assets/image (1381).png" alt=""><figcaption></figcaption></figure>


   6.  匯總：當篩選條件為特定幣種時，右下角會顯示部分支付、已完成支付及已轉賬金額的總數。

       <figure><img src="../../../.gitbook/assets/image (1382).png" alt=""><figcaption></figcaption></figure>


2. 批量轉賬單記錄 - 當訂單滿足轉賬規則時（第一頁第五部分），即會建立一筆記錄。<br>
   1.  批量轉賬單記錄：如需查看批量轉賬單記錄，請在 WaaS 訂單模式下點擊「批量轉賬單記錄」。

       <figure><img src="../../../.gitbook/assets/image (1383).png" alt=""><figcaption></figcaption></figure>


   2.  查看詳情：點擊記錄查看批量轉賬單詳情，同時可查看每條轉賬單記錄。轉賬單是其同一收款地址的訂單歸為一組。

       <figure><img src="../../../.gitbook/assets/image (1384).png" alt=""><figcaption></figcaption></figure>


   3.  篩選：使用右上角的「篩選」圖示篩選批量轉賬單記錄（例如按狀態、幣種或創建時間）。

       <figure><img src="../../../.gitbook/assets/image (1385).png" alt=""><figcaption></figcaption></figure>


   4.  時區：點擊表頭顯示的時區，即可切換顯示時區。

       <figure><img src="../../../.gitbook/assets/image (1386).png" alt=""><figcaption></figcaption></figure>


   5.  導出：使用右上角的「導出」圖示導出批量轉賬單記錄。導出結果按步驟 3 所設的條件篩選，時區則跟隨步驟 4。

       <figure><img src="../../../.gitbook/assets/image (1387).png" alt=""><figcaption></figcaption></figure>


   6.  匯總：當篩選條件為特定幣種時，右下角會顯示轉賬失敗、轉賬中及已轉賬金額的總數。

       <figure><img src="../../../.gitbook/assets/image (1388).png" alt=""><figcaption></figcaption></figure>


3. 異常支付單記錄 - 當在付款觸發 AML 規則時或付款已完成但無法匹配任何訂單收款邏輯時建立。<br>
   1.  異常支付單記錄：如需查看異常支付單記錄，請在 WaaS 訂單模式下點擊「異常支付單記錄」。

       <figure><img src="../../../.gitbook/assets/image (1389).png" alt=""><figcaption></figcaption></figure>


   2.  查看詳情：點擊記錄查看異常支付單詳情，包括收款地址、鏈上時間、原因等資訊。

       <figure><img src="../../../.gitbook/assets/image (1390).png" alt=""><figcaption></figcaption></figure>


   3.  篩選：使用右上角的「篩選」圖示篩選異常支付單記錄（例如按交易哈希、幣種或創建時間）。

       <figure><img src="../../../.gitbook/assets/image (1391).png" alt=""><figcaption></figcaption></figure>


   4.  時區：點擊表頭顯示的時區，即可切換顯示時區。

       <figure><img src="../../../.gitbook/assets/image (1392).png" alt=""><figcaption></figcaption></figure>


   5.  導出：使用右上角的「導出」圖示導出異常支付單記錄。導出結果按步驟 3 所設的條件篩選，時區則跟隨步驟 4。

       <figure><img src="../../../.gitbook/assets/image (1393).png" alt=""><figcaption></figcaption></figure>


   6.  匯總：當篩選條件為特定幣種時，右下角會顯示異常支付單、已轉賬及轉賬手續費的總數。

       <figure><img src="../../../.gitbook/assets/image (1394).png" alt=""><figcaption></figcaption></figure>


   7.  自行轉賬：商戶可在 Cregis 客戶端自行轉賬異常支付。點擊「轉賬」按鈕即可發起；僅限同鏈同幣。

       <figure><img src="../../../.gitbook/assets/image (1395).png" alt=""><figcaption></figcaption></figure>


   8.  收款地址及備註：商戶可手動輸入轉賬的收款地址，並為該筆轉賬設定備註。

       <figure><img src="../../../.gitbook/assets/image (1396).png" alt=""><figcaption></figcaption></figure>


   9.  服務費率：如 Cregis 團隊已為您的項目設定費率，所有幣種均採用相同費率；否則預設費率為 1%。\
       最低服務費：如待轉賬的幣種與您已設定的轉賬幣種一致，最低費用將與「設定」→「收款及轉賬」頁面所示的標準收費相同。如 Cregis 團隊已為您的帳戶減免最低服務費，此處亦不收取最低費用。否則，最低費用按下表幣種而定；未列入表中的幣種，按等值 1 USD 收取（以 CoinMarketCap 即時匯率換算）。

       <figure><img src="../../../.gitbook/assets/image (1397).png" alt=""><figcaption></figcaption></figure>



| 幣種                                                                                                   | 最低交易手續費     |
| ---------------------------------------------------------------------------------------------------- | ----------- |
| USDT-TRC20, USDT-ERC20                                                                               | 1 USDT      |
| USDT-BEP20, USDT-Solana, USDT-Polygon, USDT-Avalanche-C, USDT-Arbitrum One                           | 0.5 USDT    |
| USDC-ERC20                                                                                           | 1 USDC      |
| USDC-Base, USDC-BEP20, USDC-Solana, USDC-Polygon, USDC-Avalanche-C, USDC-Arbitrum One, USDC-Optimism | 0.5 USDC    |
| TRON                                                                                                 | 1 TRX       |
| Solana                                                                                               | 0.0002 SOL  |
| BNB-BSC                                                                                              | 0.0002 BNB  |
| Ethereum, Base, Arbitrum One, Optimism                                                               | 0.0002 ETH  |
| Bitcoin                                                                                              | 0.00001 BTC |

請注意：<br>

* 僅異常支付單與 AML 不相符時才可在客戶端進行轉賬。如與 AML 有關，請聯絡 Cregis 支援團隊。<br>
* 如交易手續費大於或等於異常支付單金額，將不允許轉賬。



4. 退款記錄 - 當已收的款項不符合所提交訂單要求時建立<br>
   1.  退款單記錄：如需查看退款單記錄，請在 WaaS 訂單模式下點擊「退款單記錄」。

       <figure><img src="../../../.gitbook/assets/image (1398).png" alt=""><figcaption></figcaption></figure>


   2.  查看詳情：點擊記錄查看退款單詳情，包括退款類型、原因等資訊。

       <figure><img src="../../../.gitbook/assets/image (1399).png" alt=""><figcaption></figcaption></figure>


   3.  篩選：使用右上角的「篩選」圖示篩選退款單記錄（例如按訂單號、退款原因或退款類型）。

       <figure><img src="../../../.gitbook/assets/image (1400).png" alt=""><figcaption></figcaption></figure>


   4.  時區：點擊表頭顯示的時區，即可切換顯示時區。

       <figure><img src="../../../.gitbook/assets/image (1401).png" alt=""><figcaption></figcaption></figure>


   5.  導出：使用右上角的「導出」圖示導出退款單記錄。導出結果按步驟 3 所設的條件篩選，時區則跟隨步驟 4。

       <figure><img src="../../../.gitbook/assets/image (1402).png" alt=""><figcaption></figcaption></figure>


   6.  匯總：當篩選條件為特定幣種時，右下角會顯示退款單、已退款及退款手續費的總數。

       <figure><img src="../../../.gitbook/assets/image (1403).png" alt=""><figcaption></figcaption></figure>


   7.  自行退款：商戶可在 Cregis 客戶端自行退款。點擊「退款」按鈕即可發起；僅限同鏈同幣。

       <figure><img src="../../../.gitbook/assets/image (1404).png" alt=""><figcaption></figcaption></figure>


   8.  收款地址及備註：商戶可手動輸入退款的收款地址，並為該筆退款設定備註。

       <figure><img src="../../../.gitbook/assets/image (1405).png" alt=""><figcaption></figcaption></figure>


   9.  退款固定手續費：僅收取固定費用，按下表幣種而定：

       <figure><img src="../../../.gitbook/assets/image (1406).png" alt=""><figcaption></figcaption></figure>



| 幣種                                                                                                   | 退款固定手續費     |
| ---------------------------------------------------------------------------------------------------- | ----------- |
| USDT-TRC20, USDT-ERC20                                                                               | 1 USDT      |
| USDT-BEP20, USDT-Solana, USDT-Polygon, USDT-Avalanche-C, USDT-Arbitrum One                           | 0.5 USDT    |
| USDC-ERC20                                                                                           | 1 USDC      |
| USDC-Base, USDC-BEP20, USDC-Solana, USDC-Polygon, USDC-Avalanche-C, USDC-Arbitrum One, USDC-Optimism | 0.5 USDC    |
| TRON                                                                                                 | 1 TRX       |
| Solana                                                                                               | 0.0002 SOL  |
| BNB-BSC                                                                                              | 0.0002 BNB  |
| Ethereum, Base, Arbitrum One, Optimism                                                               | 0.0002 ETH  |
| Bitcoin                                                                                              | 0.00001 BTC |

請注意：



* 如退款手續費大於或等於退款金額，將不允許退款。



5. 異常回調 - 當回調未能送達至回調網址<br>
   1.  異常回調記錄：如需查看異常回調記錄，請在 WaaS 訂單模式下點擊「異常回調」。

       <figure><img src="../../../.gitbook/assets/image (1407).png" alt=""><figcaption></figcaption></figure>


   2.  查看詳情：點擊記錄查看回調詳情、支付信息及錢包提幣等資訊。

       <figure><img src="../../../.gitbook/assets/image (1408).png" alt=""><figcaption></figcaption></figure>


   3.  篩選：使用右上角的「篩選」圖示篩選異常回調記錄（例如按回調網址、回調時間等）。

       <figure><img src="../../../.gitbook/assets/image (1409).png" alt=""><figcaption></figcaption></figure>


   4.  時區：點擊表頭顯示的時區，即可切換顯示時區。

       <figure><img src="../../../.gitbook/assets/image (1410).png" alt=""><figcaption></figcaption></figure>


   5.  重試或忽略：商戶可對單筆回調執行重試或忽略；亦可在左側點選對多筆回調執行批量重試或批量忽略。

       <figure><img src="../../../.gitbook/assets/image (1411).png" alt=""><figcaption></figcaption></figure>


   6.  以新回調網址重試：如商戶想更改某一筆回調網址，可點擊該記錄上的「重試」，再輸入。

       <figure><img src="../../../.gitbook/assets/image (1412).png" alt=""><figcaption></figcaption></figure>


6. 歷史回調 - 當回調已成功送達至回調網址<br>
   1.  歷史回調記錄：如需查看歷史回調記錄，請在 WaaS 訂單模式下點擊「歷史回調」。

       <figure><img src="../../../.gitbook/assets/image (1413).png" alt=""><figcaption></figcaption></figure>


   2.  查看詳情：點擊記錄查看回調詳情、支付信息及錢包提幣等資訊。

       <figure><img src="../../../.gitbook/assets/image (1414).png" alt=""><figcaption></figcaption></figure>


   3.  篩選：使用右上角的「篩選」圖示篩選歷史回調記錄（例如按回調網址、回調時間等）。

       <figure><img src="../../../.gitbook/assets/image (1415).png" alt=""><figcaption></figcaption></figure>


   4.  時區：點擊表頭顯示的時區，即可切換顯示時區。

       <figure><img src="../../../.gitbook/assets/image (1416).png" alt=""><figcaption></figcaption></figure>







