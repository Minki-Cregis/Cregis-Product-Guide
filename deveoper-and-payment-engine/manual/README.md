# WaaS項目

Cregis提供標準化API，允許企業將我們的錢包無縫整合到他們的應用中，確保流暢的用戶體驗和高效運營。透過“錢包即服務”（WaaS），企業無需建構或維護自己的錢包基礎設施即可提供數字錢包服務，簡化實施流程並降低開發成本。

## 1. 生成地址

<figure><img src="../../.gitbook/assets/image (527).png" alt=""><figcaption></figcaption></figure>

通過API，企業可以生成隸屬於企業主地址的子地址。這些子地址可以分配給用戶以接收加密貨幣支付。Cregis提供“歸集”功能，將所有子地址的資產歸集至指定錢包地址，方便用戶管理。成功歸集的資金和礦工費可在錢包交易記錄中查詢。



## 2. 轉出（提現或支付）

<figure><img src="../../.gitbook/assets/image (528).png" alt=""><figcaption></figcaption></figure>

企業轉帳或提現操作需通過Cregis企業錢包進行。為確保請求安全，需向Cregis API伺服器請求IP地址並添加至白名單，Cregis API僅允許白名單中的IP地址訪問。

