# 簽名

當交易完成必要的審批流程後，會進入簽名階段。符合簽名條件且當前賬號具有簽名操作權限時，交易會進入協作 > 待簽名，簽名人可對交易進行簽名或駁回。Cregis 支持單筆簽名和批量簽名，幫助團隊高效處理待簽名交易。簽名完成後，可以在協作 > 已簽名中查看已經處理的簽名記錄。

重要提示

* 如果交易的接收方地址為黑名單地址，該交易只能駁回，不允許簽名。
* 批量簽名單次僅支持處理相同幣種的交易，不支持多幣種混合簽名。
* 批量簽名僅支持單簽錢包發起的單筆發送交易和 API 發起的交易。
* 多簽錢包發起的交易、Swap 應用發起的交易以及批量發送交易，暫不支持批量簽名，需要逐筆處理。

## **單筆簽名**

由於單簽錢包和多簽錢包的簽名機制不同，單筆簽名需要根據交易的出款錢包類型進行處理。

### **單簽錢包交易簽名**

對於由單簽錢包發起的交易，只需一人就可以對交易執行簽名。進入協作 > 待簽名，找到需要處理的交易，點擊交易右側的「處理」。

<figure><img src="../../.gitbook/assets/image (1154).png" alt=""><figcaption></figcaption></figure>

進入簽名詳情後，可以查看該筆交易的詳細信息，確認交易信息後，可以根據實際情況選擇：

**簽名**：確認授權該交易執行。\
**駁回**：拒絕該交易，不再繼續簽名。

如果接收方為黑名單地址，則只能選擇駁回，無法簽名。

<figure><img src="../../.gitbook/assets/image (1155).png" alt=""><figcaption></figcaption></figure>

點擊「簽名」後，彈出礦工費彈窗，確認礦工費後，點擊「確定」。

<figure><img src="../../.gitbook/assets/image (1156).png" alt=""><figcaption></figcaption></figure>

系統會要求進行身份驗證，輸入交易密碼並點擊「確定」。

<figure><img src="../../.gitbook/assets/image (1157).png" alt=""><figcaption></figcaption></figure>

身份驗證通過後，進入交易簽名頁面，簽名成功後，系統自動將交易廣播上鏈，並提示操作成功。

<figure><img src="../../.gitbook/assets/image (1158).png" alt=""><figcaption></figcaption></figure>

### **多簽錢包交易簽名**

對於多簽錢包的交易需要滿足錢包配置的簽名門限，因此與單簽錢包的處理方式不同。進入協作 > 待簽名後，選擇需要處理的多簽錢包交易，點擊「處理」。

<figure><img src="../../.gitbook/assets/image (1159).png" alt=""><figcaption></figcaption></figure>

進入簽名詳情後，可以查看該筆交易的詳細信息，確認交易信息後，可以根據實際情況選擇：

**簽名**：確認授權該交易執行，需其他簽名人參與。\
**駁回**：拒絕該交易，不再繼續簽名。如果接收方為黑名單地址，則只能選擇駁回，無法簽名。

<figure><img src="../../.gitbook/assets/image (1160).png" alt=""><figcaption></figcaption></figure>

點擊「簽名」後，系統會要求進行身份驗證，輸入交易密碼並點擊「確定」。

<figure><img src="../../.gitbook/assets/image (1161).png" alt=""><figcaption></figcaption></figure>

身份驗證通過後，進入等待頁面，需等待錢包其他成員加入，並且滿足簽名門限後，才能完成簽名。

<figure><img src="../../.gitbook/assets/image (1162).png" alt=""><figcaption></figcaption></figure>

發起交易簽名請求後，錢包的其他在線成員將會收到邀請通知，點擊「多簽邀請」。

<figure><img src="../../.gitbook/assets/image (1163).png" alt=""><figcaption></figcaption></figure>

確認交易信息後，點擊「加入」。

<figure><img src="../../.gitbook/assets/image (1164).png" alt=""><figcaption></figcaption></figure>

系統會要求進行身份驗證，輸入交易密碼並點擊「確定」。

<figure><img src="../../.gitbook/assets/image (1165).png" alt=""><figcaption></figcaption></figure>

當參與成員達到簽名門限要求，發起人點擊「確定」。

<figure><img src="../../.gitbook/assets/image (1166).png" alt=""><figcaption></figcaption></figure>

彈出礦工費彈窗，確認礦工費後，點擊「確定」。

<figure><img src="../../.gitbook/assets/image (1167).png" alt=""><figcaption></figcaption></figure>

進入交易簽名頁面，簽名成功後，系統自動將交易廣播上鏈，並提示操作成功。

<figure><img src="../../.gitbook/assets/image (1168).png" alt=""><figcaption></figcaption></figure>

## **批量簽名**

當待簽名交易較多時，可以使用批量簽名一次處理多筆交易，提高簽名效率。進入協作 > 待簽名，點擊右上角的「批處理」。

<figure><img src="../../.gitbook/assets/image (1169).png" alt=""><figcaption></figcaption></figure>

選擇要進行批量簽名的幣種，點擊「查看」。

<figure><img src="../../.gitbook/assets/image (1170).png" alt=""><figcaption></figcaption></figure>

勾選需要處理的交易，選擇交易後，可以根據實際情況選擇：

**簽名**：確認授權該交易執行。\
**駁回**：拒絕該交易，不再繼續簽名。

<figure><img src="../../.gitbook/assets/image (1171).png" alt=""><figcaption></figcaption></figure>

點擊「簽名」後，系統顯示本次批量簽名包含的交易統計，點擊「確定」。

<figure><img src="../../.gitbook/assets/image (1172).png" alt=""><figcaption></figcaption></figure>

點擊「確定」後，彈出礦工費彈窗，確認礦工費後，點擊「確定」。

<figure><img src="../../.gitbook/assets/image (1173).png" alt=""><figcaption></figcaption></figure>

系統會要求進行身份驗證，輸入交易密碼並點擊「確定」。

<figure><img src="../../.gitbook/assets/image (1174).png" alt=""><figcaption></figcaption></figure>

身份驗證通過後，系統執行批量簽名。

<figure><img src="../../.gitbook/assets/image (1175).png" alt=""><figcaption></figcaption></figure>
