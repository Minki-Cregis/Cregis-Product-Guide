---
description: 每月財務對帳時，從「訂單記錄」或「批量轉賬記錄」導出訂單，即可快速取得所需的總額。
---

# 財務對帳

為避免對帳期間訂單狀態更新為已取消，您可在每月 7 日之後進行對帳，因為 7 天是補款的最長等待時間。過了 7 日之後，上月的所有訂單均會處於終態之一：已支付、已轉賬、已取消或已超時。



1.  實收金額：如商戶想查核全部實收金額，可將狀態篩選為已支付及已轉賬，然後總和「實收金額」的數值。實收金額指所有向付款方收取的金額，扣除所有部分退款的金額。這正是付款方存入您專屬地址的金額。請注意，金額單位以收款幣種為準，商戶需按幣種分開，然後計算總和，方能得出正確總額。

    <figure><img src="../../../.gitbook/assets/image (1417).png" alt=""><figcaption></figcaption></figure>


2.  服務費總額：如商戶想查核全部服務費，可在狀態為已支付及已轉賬的記錄中查看「服務費」欄位。此服務費的單位同樣以收款幣種為準，商戶需按幣種分開，然後計算總和，方能得出正確總額。

    <figure><img src="../../../.gitbook/assets/image (1418).png" alt=""><figcaption></figcaption></figure>


3.  了解服務費的扣除方式：服務費的扣除方式視幣種而定。如支付幣種為穩定幣，轉賬金額會與實收金額完全相同；如為非穩定幣，轉賬金額會先扣除服務費。「扣費從」欄位可協助商戶判斷轉賬金額是否已扣除服務費。

    <figure><img src="../../../.gitbook/assets/image (1419).png" alt=""><figcaption></figcaption></figure>


4.  轉賬時間及交易哈希：如要查詢轉賬時間及交易哈希，商戶可將訂單表中的「批量轉賬單號」對應至轉賬單表。請注意，如多筆訂單共用同一收款地址，一筆轉賬可關聯多筆訂單。

    <figure><img src="../../../.gitbook/assets/image (1420).png" alt=""><figcaption></figcaption></figure>

    <figure><img src="../../../.gitbook/assets/image (1421).png" alt=""><figcaption></figcaption></figure>


5.  每筆訂單的支付資料：如商戶想了解每筆訂單的支付資料，可將訂單表中的「訂單編號」對應至支付單表。

    <figure><img src="../../../.gitbook/assets/image (1422).png" alt=""><figcaption></figcaption></figure>

    <figure><img src="../../../.gitbook/assets/image (1423).png" alt=""><figcaption></figcaption></figure>


6.  識別進入退款的已取消訂單：如要找出進入退款的已取消訂單，商戶可將訂單表中的「訂單編號」對應至退款單表。請注意，退款金額同樣以退款幣種為準。商戶亦可查找哪些退款尚未完成。

    <figure><img src="../../../.gitbook/assets/image (1422).png" alt=""><figcaption></figcaption></figure>

    <figure><img src="../../../.gitbook/assets/image (1424).png" alt=""><figcaption></figcaption></figure>

    <br>
