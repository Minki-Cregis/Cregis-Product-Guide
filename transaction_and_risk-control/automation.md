# 自動歸集／簽名

## 什麼是自動歸集／簽名？

這項自動化功能讓使用者可以根據預設的規則進行自動資金歸集和交易簽名，無需企業安排人手進行持續監控。一旦設定好規則，系統便可24小時不間斷地按照設定規則運行，大幅減少人工干預。例如，過去企業可能需要每天手動進行資金歸集，但有了自動化功能，使用者可以設定每隔多長時間自動歸集資金。此外，還可以根據特定的幣種且達到某個金額數值後再啟動歸集流程。目前，自動簽名功能僅限於API出金操作，並只對單簽錢包開放。另外，這些自動化功能全部都是本地化進行，使用者只需要保持在線狀態便可以執行，這既保證了系統的安全性，也為需要頻繁交易的企業帶來了極大的營運效率提升。

<figure><img src="../.gitbook/assets/img_v3_0215h_c6e42ec6-68ce-48ec-ae98-51f5a19722hu.jpg" alt=""><figcaption></figcaption></figure>

## 收費表及開通流程

* 目前自動化功能只開放於月費用戶，並需<mark style="color:green;">**每月額外支付 USD $500**</mark>才可以使用此功能。如需開通可到以下帳戶介面，點擊「開通」。

<figure><img src="../.gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

* 點擊後會有視窗彈出，用戶可以選擇所需的月份並按提交。

<figure><img src="../.gitbook/assets/image (1) (1).png" alt=""><figcaption></figcaption></figure>

* 提交訂單後可以立即支付，支付成功後便可開通。

<figure><img src="../.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

## 操作手冊

請於操作前先確認你已開通自動化功能。

1. 進入自動化功能頁面，並點擊「創建規則」。

<figure><img src="../.gitbook/assets/img_v3_0215h_13840b1b-8151-49e5-9d09-ad16088f27hu.jpg" alt=""><figcaption></figcaption></figure>

2. 創建自動歸集規則

點擊「創建規則」後，右邊有欄目彈出可以開始設定。

<figure><img src="../.gitbook/assets/img_v3_0215h_da956a38-edb7-43df-aef2-64d30024b4hu.jpg" alt=""><figcaption></figcaption></figure>

**基礎設置**&#x20;

創建規則時先設置名稱及類型，選擇「自動歸集」類型後，便會有欄目彈出需選擇歸集類型和WaaS項目。

<figure><img src="../.gitbook/assets/img_v3_0215h_1b54db81-0512-425c-8516-e1a20f15ffhu.jpg" alt=""><figcaption></figcaption></figure>

歸集類型分為系統歸集和API歸集，系統歸集是指根據您設定的規則，系統自動歸集符合條件的子地址資金；API歸集是指根據您設定的規則，歸集由API發起的歸集請求。

<figure><img src="../.gitbook/assets/image (278).png" alt="" width="298"><figcaption></figcaption></figure>

**觸發規則**

觸發規則中需要設定幣種、歸集時間及收款地址條件。

*   幣種 \
    每個規則中只允許設定一種幣種，按添加時會顯示你所選的項目預設錢包內已設定的幣種。設定幣種後需設立觸發自動歸集的金額，大於及小於的條件可以同時符合。如想設定$100-$200時，可設定大於等於100及小於等於200。\
    <mark style="color:green;">**請注意如果設定條件不合理時將無法成功創建規則，例如小於等於50及大於等於51。**</mark><br>

    <figure><img src="../.gitbook/assets/image (279).png" alt="" width="295"><figcaption></figcaption></figure>
* 執行動作 \
  用戶可選擇每隔一段時間執行或是每天於特定的時間點進行自動歸集。自定義執行時間是以當前開啟自動歸集任務之設備的本地時間為準。\
  \
  **注意： 若不同時區的成員先後開啟同一條規則，系統將依據各操作者所在時區的本地時間分別觸發，可能導致同一周期內出現多次歸集執行。**

<figure><img src="../.gitbook/assets/image (280).png" alt=""><figcaption></figcaption></figure>

* 收款地址 \
  收款地址目前只支持選擇當前項目錢包的地址進行收款，所以已系統會默認設定該錢包的預設收款地址。

<figure><img src="../.gitbook/assets/image (281).png" alt="" width="292"><figcaption></figcaption></figure>

* 完成後點擊提交，提交後需進行身份認證，認證成功即創建完成。

<figure><img src="../.gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>

* 創建後需啟用規則才會生效，啟用時需當前設備已導入錢包分片，並且進行密碼及Google雙重驗證，驗證成功後正式開始使用。

<figure><img src="../.gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>

* 歸集成功後可到項目地址頁面，上面會顯示「自動歸集中」。請注意自動歸集進行中必須保持客戶端處於在線狀態，否則自動歸集中斷。

<figure><img src="../.gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>

3. 創建自動簽名規則

點擊「創建規則」後，右邊有欄目彈出可以開始設定。

<figure><img src="../.gitbook/assets/img_v3_0215h_1b54db81-0512-425c-8516-e1a20f15ffhu (1).jpg" alt=""><figcaption></figcaption></figure>

**基礎設置**\
創建規則時先設置名稱及類型，選擇「自動簽名」類型後，便會有欄目彈出需選擇提幣類型和出款錢包，**請注意目前只支持單簽錢包並使用默認付款地址進行簽名出款。**

<figure><img src="../.gitbook/assets/image (6).png" alt=""><figcaption></figcaption></figure>

提幣類型分為提幣和子地址API出款，提幣是指根據您設定的規則，系統自動簽名符合條件的API提幣申請；子地址API出款是指根據您設定的規則，系統自動簽名符合條件的子地址API出款申請。

<figure><img src="../.gitbook/assets/image (288).png" alt="" width="298"><figcaption></figcaption></figure>

**觸發規則**\
觸發規則中需要設定幣種、出金類型及執行動作條件。

* 幣種 \
  每個規則中只允許設定一種幣種，按添加時會顯示你所選的出款錢包內已設定的幣種。設定幣種後需設立觸發自動簽名的金額，大於及小於的條件可以同時符合。如想設定$100-$200時，可設定大於等於100及小於等於200。
* <mark style="color:green;">**請注意如果設定條件不合理時將無法成功創建規則，例如小於等於50及大於等於51。**</mark>

<figure><img src="../.gitbook/assets/image (289).png" alt="" width="298"><figcaption></figcaption></figure>

* 出金類型 \
  由於目前只支持API出金，所以在此部份需要選擇你需要進行出金的API。

<figure><img src="../.gitbook/assets/image (290).png" alt="" width="297"><figcaption></figcaption></figure>

* 執行動作 \
  這裡可以進行定時簽名的設定，**這裡的時間目前以UTC+8為準**。另外用戶需設置每隔多少分鐘進行一次簽名，觸發時如多於一筆會以打包形式上鏈，某些鏈可以為用戶節省礦工費。

<figure><img src="../.gitbook/assets/image (291).png" alt="" width="291"><figcaption></figcaption></figure>

* 完成後點擊提交，提交後需進行身份認證，認證成功即創建完成。

<figure><img src="../.gitbook/assets/image (1219).png" alt=""><figcaption></figcaption></figure>

* 啟用後可到協作頁面，右下會顯示自動簽名進行中。請注意自動簽名進行中必須保持客戶端在線狀態，否則自動簽名會中斷。

<div><figure><img src="../.gitbook/assets/image (1220).png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/image (1221).png" alt=""><figcaption></figcaption></figure></div>

4. ### 編輯及刪除自動化規則

* 編輯規則

已創建的規則可以在規則配置頁面進行編輯，進行編輯前必須先禁用規則，禁用時需要進行身份驗證。

<figure><img src="../.gitbook/assets/image (1222).png" alt=""><figcaption></figcaption></figure>

* 刪除規則&#x20;

刪除已創建的規則可以在規則配置頁面中進行，刪除前必須先禁用規則，禁用時需要進行身份驗證。

<figure><img src="../.gitbook/assets/image (1223).png" alt=""><figcaption></figcaption></figure>

5. ### 查看自動化日誌

進入執行日誌可以看到每一個規則的動向，包括日期時間、操作人員及動作。

<figure><img src="../.gitbook/assets/image (1224).png" alt=""><figcaption></figcaption></figure>

在此頁面用戶亦可根據操作日期、操作人或日誌類型進行篩選，同時搜尋欄亦支持使用規則名稱及編號去搜尋相關記錄。

<figure><img src="../.gitbook/assets/image (1225).png" alt=""><figcaption></figcaption></figure>

6. ### 觸發自動歸集

如觸發自動歸集的規則條件，系統便會進行自動歸集，用戶可到項目地址查看自動歸集詳情

<figure><img src="../.gitbook/assets/image (1226).png" alt=""><figcaption></figcaption></figure>

* 詳情中會顯示運行時長、開啟時間及已歸集的筆數及金額，另外交易記錄亦有列明每筆歸集的記錄。

<figure><img src="../.gitbook/assets/image (1228).png" alt=""><figcaption></figcaption></figure>

<figure><img src="https://0xcregis.sg.larksuite.com/space/api/box/stream/download/asynccode/?code=MDc1MDk0MmM0YzEyZTRmNzlmYTNiY2RmY2I1NDM1MmFfdENVMjBwTk9rRVE1UHRFRXNtb1pRTUNKVTJ4NjdlVGRfVG9rZW46SGlsamJleGVob3A0cGt4dXUwd2xqd2RxZ0ljXzE3Mjk4MzUyNzM6MTcyOTgzODg3M19WNA" alt=""><figcaption></figcaption></figure>

* 如果因礦工費不足導致自動歸集暫停，有提示顯示需要充值，用戶可直接於此頁面按「充值」，然後可透過充值彈窗的地址及 QR 碼進行充值，充值後會在下一個觸發點再執行動作。

<figure><img src="../.gitbook/assets/image (1227).png" alt="" width="375"><figcaption></figcaption></figure>



7. ### 觸發自動簽名

* 如觸發自動簽名的規則條件，系統便會進行自動簽名，用戶可到協作頁查看自動簽名詳情，右下會出現「自動簽名運行中」的圖標。

<div><figure><img src="../.gitbook/assets/image (1229).png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/image (1230).png" alt=""><figcaption></figcaption></figure></div>

* 詳情中會顯示運行時長、開啟時間、已簽名的筆數、金額及簽名所用的礦工費，另外交易記錄有顯示每筆歸集的記錄。如果因礦工費不足導致自動簽名暫停，有提示顯示需要充值，用戶可直接於此頁面按「充值」，然後可透過彈窗的地址及 QR 碼進行充值，充值後會在下一個觸發點再執行動作。

<figure><img src="../.gitbook/assets/image (608).png" alt=""><figcaption></figcaption></figure>

## 實際使用場景

實際的設置需根據用戶自身需求進行，以下是一些場照的自動歸集／簽名設置。

**場景一：我想每天定期為項目子地址中的USDT進行歸集**

這種情況下只要項目內地址有USDT都會觸發條件，而用戶只需要設定幣種及自定義每天歸集時間，例如每天的12:00分時進行。

<figure><img src="../.gitbook/assets/image (609).png" alt="" width="314"><figcaption></figcaption></figure>

**場景二：周末時只要項目內的出金金額少於USDT $100可自動簽名**

這種情況下需要設定幣種及定時簽名的日子，同時也要列明隔多久才簽一次。

<figure><img src="../.gitbook/assets/image (610).png" alt="" width="301"><figcaption></figcaption></figure>
