# 地址簿

地址簿用於集中管理鏈上地址的風險屬性，支援維護 白名單 和 黑名單 兩類地址。

* 白名單：用於記錄可信地址，可作為風控放行、地址辨識、內部常用地址管理的依據，並且可在發送交易時快速選擇。
* 黑名單：用於記錄風險地址、禁止交易地址或需重點攔截的地址。

用戶可在用戶端中對地址進行新增、編輯、刪除、篩選和批次匯入，便於風控團隊統一維護地址資料。\
功能入口：風控 → 地址簿 → 白名單 / 黑名單

## 新增白名單地址

點擊白名單頁面的「新增」按鈕並選擇幣種。

<figure><img src="../.gitbook/assets/image (1085).png" alt=""><figcaption></figcaption></figure>

進入新增頁面後，可直接在表格中填寫地址資訊，如需新增多條地址，可點擊表格左下角的「+」新增新行，或點擊頁面右上角的「上傳表單」批次匯入地址。

<figure><img src="../.gitbook/assets/image (1086).png" alt=""><figcaption></figcaption></figure>

確認無誤後，點擊介面左下角的「儲存」按鈕。

<figure><img src="../.gitbook/assets/image (1087).png" alt=""><figcaption></figcaption></figure>

完成身分驗證，則新增白名單地址成功。

<figure><img src="../.gitbook/assets/image (1088).png" alt=""><figcaption></figcaption></figure>

## 編輯白名單地址

在白名單列表中找到目標地址，點擊「編輯」按鈕。

<figure><img src="../.gitbook/assets/image (1089).png" alt=""><figcaption></figcaption></figure>

進入白名單編輯頁面，修改幣種、別名、地址相關資訊。

<figure><img src="../.gitbook/assets/image (1090).png" alt=""><figcaption></figcaption></figure>

確認修改後，點擊「儲存」按鈕，完成身分驗證，則編輯成功。<br>

<figure><img src="../.gitbook/assets/image (1091).png" alt=""><figcaption></figcaption></figure>

## 刪除白名單地址

在白名單列表中找到目標地址，點擊「刪除」按鈕。

<figure><img src="../.gitbook/assets/image (1092).png" alt=""><figcaption></figcaption></figure>

點擊刪除白名單地址確認彈窗的「確定」按鈕，完成身分驗證，則刪除成功。

<figure><img src="../.gitbook/assets/image (1093).png" alt=""><figcaption></figcaption></figure>

## 開啟/關閉白名單校驗

開啟後，僅允許向已新增至白名單的地址發送交易，未加入白名單的地址將無法發起交易，白名單校驗僅對用戶端手動發起的交易生效，透過 API 發起的提幣請求，不校驗白名單。

功能入口：管理 → 團隊安全 → 白名單校驗

<figure><img src="../.gitbook/assets/image (1094).png" alt=""><figcaption></figcaption></figure>

新增黑名單地址點擊黑名單頁面的「新增」按鈕。

<figure><img src="../.gitbook/assets/image (1098).png" alt=""><figcaption></figcaption></figure>

進入新增頁面後，可直接在表格中填寫地址資訊，如需新增多條地址，可點擊表格左下角的「+」新增新行，或點擊頁面右上角的「上傳表單」批次匯入地址。

<figure><img src="../.gitbook/assets/image (1097).png" alt=""><figcaption></figcaption></figure>

確認無誤後，點擊介面左下角的「儲存」按鈕，則新增黑名單地址成功。

<figure><img src="../.gitbook/assets/image (1099).png" alt=""><figcaption></figcaption></figure>

**編輯黑名單地址**

在黑名單列表中找到目標地址，點擊「編輯」按鈕。

<figure><img src="../.gitbook/assets/image (1100).png" alt=""><figcaption></figcaption></figure>

進入黑名單編輯頁面，修改別名、地址相關資訊。

<figure><img src="../.gitbook/assets/image (1101).png" alt=""><figcaption></figcaption></figure>

確認修改後，點擊「儲存」按鈕，完成身分驗證，則編輯成功。

<figure><img src="../.gitbook/assets/image (1102).png" alt=""><figcaption></figcaption></figure>

## 刪除黑名單地址

在黑名單列表中找到目標地址，點擊「刪除」按鈕。

<figure><img src="../.gitbook/assets/image (1103).png" alt=""><figcaption></figcaption></figure>

點擊刪除黑名單地址確認彈窗的「確定」按鈕，完成身分驗證，則刪除成功。

<figure><img src="../.gitbook/assets/image (1104).png" alt=""><figcaption></figcaption></figure>
