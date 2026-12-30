# 角色

團隊成員可使用的功能由其分配的角色決定Cregis支持創建、編輯和刪除角色，允許精確管理每個成員在團隊中的權限。每個角色的權限範圍可以根據具體需求進行細緻調整。包含所有權限的超級管理員角色無法編輯或刪除。

## 權限說明

以下為各權限的功能定義，請根據團隊角色進行配置。

### 錢包

<table><thead><tr><th width="239.03125">權限</th><th>定義</th></tr></thead><tbody><tr><td>創建錢包</td><td>允許創建錢包。</td></tr></tbody></table>

<mark style="color:green;">**請注意錢包有獨立的權限設置，詳情可參考**</mark>[<mark style="color:blue;">**錢包成員管理**</mark>](wallet/members.md)<mark style="color:green;">**。**</mark>

### 協作

<table><thead><tr><th width="239.03125">權限</th><th>定義</th></tr></thead><tbody><tr><td>審批</td><td>允許處理指定審批人是本人的流程。</td></tr><tr><td>查看所有協作數據</td><td>允許查看所有團隊協作數據，包括申請、審批及簽名。</td></tr><tr><td>付款申請</td><td>允許提出付款申請。</td></tr><tr><td>簽名</td><td>允許處理指定簽名人是本人或未有指定簽名人的流程。</td></tr></tbody></table>

<mark style="color:green;">**請注意審批及簽名只是開放操作權限，但實則視乎流程是否需要該成員審批以及該成員是否有分片進行簽名。**</mark>

### WaaS項目

<table><thead><tr><th width="239.03125">權限</th><th>定義</th></tr></thead><tbody><tr><td>查看</td><td>允許查看項目頁面的所有項目。</td></tr><tr><td>創建項目</td><td>允許為團隊創建新項目。</td></tr><tr><td>回調處理</td><td>允許處理回調記錄，包括重推或忽略。</td></tr><tr><td>API接入</td><td>允許用戶可查看API Key及網關伺服器。</td></tr><tr><td>歸集</td><td>允許為項目子地址進行歸集。</td></tr><tr><td>重置API Key</td><td>允許重置API Key。</td></tr><tr><td>創建地址</td><td>允許為項目手動創建地址。</td></tr><tr><td>發送交易</td><td>允許發起項目子地址的發送交易流程。</td></tr><tr><td>地址禁用</td><td>允許禁用或啟用項目子地址。</td></tr><tr><td>通知配置</td><td>允許修改項目內的通知配置。</td></tr></tbody></table>

### 支付引擎

<table><thead><tr><th width="239.03125">權限</th><th>定義</th></tr></thead><tbody><tr><td>查看</td><td>允許查看支付引擎頁面。</td></tr><tr><td>創建項目</td><td>允許創建新的支付引擎項目。</td></tr><tr><td>編輯項目</td><td>允許編輯項目名稱及通知配置。</td></tr><tr><td>API接入</td><td>允許成員可查看該支付引擎項目的API Key及網關伺服器。</td></tr><tr><td>重置API Key</td><td>允許成員可重置API Key。</td></tr><tr><td>結算配置</td><td>允許成員可以編輯該支付引擎項目的結算配置。</td></tr><tr><td>轉賬</td><td>允許成員</td></tr></tbody></table>

### 交易記錄

<table><thead><tr><th width="239.03125">權限</th><th>定義</th></tr></thead><tbody><tr><td>查看</td><td>允許查看團隊賬單，包括所有錢包的出入金。</td></tr><tr><td>匯出</td><td>允許匯出及下載賬單記錄。</td></tr></tbody></table>

### 策略

<table><thead><tr><th width="239.03125">權限</th><th>定義</th></tr></thead><tbody><tr><td>查看</td><td>允許查看團隊策略頁面。</td></tr><tr><td>新增策略</td><td>允許新增策略。</td></tr><tr><td>修改策略</td><td>允許修改、啟用及禁用策略。</td></tr><tr><td>刪除策略</td><td>允許刪除策略。</td></tr><tr><td>策略日志</td><td>允許查看團隊策略日誌。</td></tr></tbody></table>

### 自動化

<table><thead><tr><th width="239.03125">權限</th><th>定義</th></tr></thead><tbody><tr><td>查看</td><td>允許查看團隊自動化頁面。</td></tr><tr><td>新增規則</td><td>允許新增規則。</td></tr><tr><td>修改規則</td><td>允許修改規則。</td></tr><tr><td>刪除規則</td><td>允許刪除規則。</td></tr><tr><td>運行規則</td><td>允許啟用或停用規則。</td></tr><tr><td>執行日誌</td><td>允許查看團隊自動化執行日誌。</td></tr></tbody></table>

### AML查詢

<table><thead><tr><th width="239.03125">權限</th><th>定義</th></tr></thead><tbody><tr><td>查看</td><td>允許查看AML查詢頁面。</td></tr><tr><td>手動查詢</td><td>允許進行手動AML查詢。</td></tr><tr><td>創建規則</td><td>允許創建自動查詢AML的規則</td></tr><tr><td>編輯規則</td><td>允許編輯自動查詢AML的規則</td></tr><tr><td>刪除規則</td><td>允許刪除自動查詢AML的規則</td></tr><tr><td>禁用／啟用規則</td><td>允許禁用或啟用自動查詢AML的規則</td></tr></tbody></table>

### 地址簿

<table><thead><tr><th width="239.03125">權限</th><th>定義</th></tr></thead><tbody><tr><td>查看</td><td>允許查看團隊地址簿。</td></tr><tr><td>新增地址簿</td><td>允許於地址簿新增地址。</td></tr><tr><td>修改地址簿</td><td>允許修改地址簿內地址。</td></tr><tr><td>刪除地址簿</td><td>允許刪除地址簿內地址。</td></tr></tbody></table>

### 訂閱

<table><thead><tr><th width="239.03125">權限</th><th>定義</th></tr></thead><tbody><tr><td>查看</td><td>允許查看團隊訂閱介面，沒有此權限的成員只能看到基本權益。</td></tr><tr><td>續費升級</td><td>允許團隊訂閱版本進行升級或續費。</td></tr><tr><td>擴容</td><td>允許為團隊進行功能擴容。</td></tr><tr><td>上幣申請</td><td>允許申請上幣。</td></tr></tbody></table>

### 成員管理

<table><thead><tr><th width="239.03125">權限</th><th>定義</th></tr></thead><tbody><tr><td>查看</td><td>允許查看團隊成員名單及其角色。</td></tr><tr><td>邀請成員</td><td>允許邀請新成員。</td></tr><tr><td>修改成員</td><td>允許修改成員角色。</td></tr><tr><td>刪除成員</td><td>允許刪除成員。</td></tr></tbody></table>

### 角色管理

<table><thead><tr><th width="239.03125">權限</th><th>定義</th></tr></thead><tbody><tr><td>查看</td><td>允許查看角色管理頁面。</td></tr><tr><td>新增角色</td><td>允許為團隊新增角色。</td></tr><tr><td>修改角色</td><td>允許修改角色權限。</td></tr><tr><td>刪除角色</td><td>允許刪除角色。</td></tr></tbody></table>

### 企業認證

<table><thead><tr><th width="239.03125">權限</th><th>定義</th></tr></thead><tbody><tr><td>啟動認證</td><td>允許啟動企業認證</td></tr><tr><td>查看認證資訊</td><td>允許查看企業認證資訊</td></tr></tbody></table>

### 應用市場

<table><thead><tr><th width="239.03125">權限</th><th>定義</th></tr></thead><tbody><tr><td>查看</td><td>允許查看應用市場</td></tr><tr><td>管理應用</td><td>允許管理獨立應用權限</td></tr></tbody></table>

請注意針對應用市場內的權限編輯需要前往[<mark style="color:green;">**應用管理頁**</mark>](../marketplace/guan-li-ying-yong.md)單獨進行編輯。

## 操作手冊

### **新增角色**

您可以通過導航至“管理” → “角色”來管理團隊的角色。在角色管理頁面，您可以添加新角色並編輯其權限，保存時需要團隊創建人的電郵驗證及您的Google驗證。

<figure><img src="../.gitbook/assets/image (113).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (114).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (116).png" alt=""><figcaption></figcaption></figure>

### **刪除角色**

您可以按照下方步驟刪除角色。請注意，刪除角色時需要完成Google驗證。

<figure><img src="../.gitbook/assets/image (117).png" alt=""><figcaption></figcaption></figure>

### **編輯角色**

您可以根據以下步驟進行角色編輯。

<figure><img src="../.gitbook/assets/image (118).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (119).png" alt=""><figcaption></figcaption></figure>
