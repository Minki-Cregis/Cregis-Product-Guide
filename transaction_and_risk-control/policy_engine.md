# 策略中心

## 什麼是策略引擎？

策略引擎是Cregis於最新版本V.2.11.0推出的一款全面風險管理工具，專為用戶提供靈活的出金管理方案。通過策略引擎，用戶可以設置詳細的規則和自動化執行動作，以規範和控制團隊成員的出金請求。這項工具未來將支持自動簽名和出款功能，還能顯著提升工作效率和管理效能，減少人工操作中的風險。 目前，策略引擎支持三種出金類型的策略定制，包括交易發送、付款申請以及API提幣。用戶可以根據具體的業務需求進行策略設計，例如限制特定幣種的出金操作，或僅在指定的時間窗口內執行相關動作。這些靈活的配置選項，使得企業能夠更加精確地控制資金流動，從而保障資產安全並優化操作流程。此外，策略引擎還提供了一個集中式的日誌查看功能，用戶可以直接在系統中查看和監控所有策略的執行情況。這一功能確保了所有出金活動的透明度，使得每一次操作都可以被完整追蹤和審核，從而進一步提升了風險管理的嚴謹性與可控性。透過即時查看和分析策略日誌，管理者能夠迅速識別潛在問題，並做出相應的調整，確保企業資金的安全性和操作的合規性。<br>

## 操作流程

### **創建策略**

進入風控頁面，點擊「策略」。

<figure><img src="../.gitbook/assets/image (101).png" alt=""><figcaption></figcaption></figure>

點擊「+」創建策略，先為策略命名然後選擇相應的類型，類型分為人工轉出以及 API 轉提幣：

* 人工轉出：透過客戶端轉出的交易，包括錢包手動轉出，以及項目內地址的手動轉出
* API 提幣：即透過 API 轉出的交易，包括所有針對 WaaS 項目發出的從錢包提幣或是子地址提幣

<figure><img src="../.gitbook/assets/image (102).png" alt=""><figcaption></figcaption></figure>

選擇好類型後可以新增規則，<mark style="color:green;">**請注意：用戶可以為錢包設定多於一條的規則，每條規則的關係是「或者」。**</mark>你可以根據你實際的場景進行觸發規則以及執行動作，最後提交並進行驗證即可成功創建。

<figure><img src="../.gitbook/assets/image (103).png" alt=""><figcaption></figcaption></figure>

### **編輯及刪除策略**

你可以在以下地方找到編輯及刪除的入口

<figure><img src="../.gitbook/assets/image (104).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (105).png" alt=""><figcaption></figcaption></figure>

## **觸發規則說明**

**發起操作配置**

規則的觸發條件會根據策略類型有所不同，人工轉出需要配置成員及出款錢包，而 API 轉出則要配置 WaaS 項目及出款的操作。

<figure><img src="../.gitbook/assets/image (313).png" alt=""><figcaption></figcaption></figure>

**操作時間**

操作時間是用於限制此策略類型的操作（人工轉出、API 轉出），用戶可選擇全天或指定時間作為條件。如選擇指定時間的話則需設定開始及結束時間，支援設定多個時段。\
<mark style="color:green;">**請注意：此時間是以 UTC+8 作為標準**</mark>

**發起幣種**

在此欄用戶可選擇發起的幣種，可選擇任意幣種或指定幣種。

* 金额条件说明：用户可为选择的发送币种设置单笔、单日或单月的金额进行限制。

## **執行動作說明**

我們一共提供三種執行動作的配置，以下是三種類型可供配置的執行動作：

* **拒絕**：系統自動拒絕出款

<figure><img src="../.gitbook/assets/image (314).png" alt=""><figcaption></figcaption></figure>

* **審批**：需要進行審批流設置，包括設定審批節點及簽名人員

<figure><img src="../.gitbook/assets/image (315).png" alt=""><figcaption></figcaption></figure>

* **簽名**：需要設定簽名人員

<figure><img src="../.gitbook/assets/image (316).png" alt=""><figcaption></figcaption></figure>

## **實際使用場景**

實際的設置需根據用戶自身需求進行，以下是一些場景的策略引擎設置

**場景一：我想限制比特幣的出款，所有比特幣相關的出款必須經過審批，並沒有使用 API 服務。**&#x5169;種類型的觸發條件及執行動作內容如下：

*   觸發條件設置

    * 選擇指定幣種 Bitcoin，並把所有傳送限額設成大於等於 0 時就觸發條件。

    <figure><img src="../.gitbook/assets/image (317).png" alt="" width="306"><figcaption></figcaption></figure>
* 執行動作設定
  *   執行動作選擇「發起審批流程」，設置相應的審批人員及簽名人員。<br>

      <figure><img src="../.gitbook/assets/image (318).png" alt="" width="307"><figcaption></figcaption></figure>

**場景二：於工作外的時間如晚上 7 點至明早 7 點不允許所有出款申請。**

* 觸發條件設置
  *   這裡要注意需分開兩個時間做設置<br>

      <figure><img src="../.gitbook/assets/image (320).png" alt="" width="300"><figcaption></figcaption></figure>
* 執行動作設定
  *   直接選擇拒絕即可<br>

      <figure><img src="../.gitbook/assets/image (865).png" alt="" width="323"><figcaption></figcaption></figure>

<br>





