# 為什麼BTC地址有不同的格式？

比特幣地址格式的多樣性源於技術升級，旨在解決早期網絡的限制，如交易處理速度、手續費和可擴展性問題。這些改進引入了新技術如隔離見證，提升了交易效率、安全性，並支持更多功能，同時保留對舊地址格式的兼容性。地址格式的演變反映了比特幣隨著需求變化不斷發展和優化的過程。&#x20;

**常見的BTC地址及用途**

| 類型                                        | 地址格式                | 特點                                                                        | 推薦用途                                                                                    |
| ----------------------------------------- | ------------------- | ------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| <p>Legacy（P2PKH/P2SH）傳統地址<br></p>         | 以「1」開頭              | 最初的比特幣地址，功能齊全。與新格式地址相比，交易大小較大和較高的礦工費                                      | 與不支援隔離見證的舊錢包或服務進行交互                                                                     |
| Nested SegWit（P2SH-P2WPKH）：隔離見證（兼容）       | <p>以「3」開頭<br></p>   | 在相容傳統地址和提高交易效率之間提供了一種折衷方案，它的交易大小較小，費用略低於傳統地址                              | 想要與舊錢包或服務相容，但仍希望享受一些隔離見證的好處                                                             |
| <p>Native SegWit（P2WPKH）：隔離見證（原生）<br></p> | <p>以「bc1」開頭<br></p> | 提供了最高的交易效率，從而實現了最小的交易大小和最低的礦工費，與其他格式相比，它們還具有改進的安全功能，減少由於比特幣塊大小的限製而導致的網路擁塞 | 通過重點優化權重，比特幣提升了效率，透過最小化區塊大小和重構交易資料儲存方式，顯著提高了網絡的可擴展性與交易處理速度，實現更順暢、更高效的交易體驗，並提升區塊內的交易吞吐量。 |

## 如何區分和設置默認收款地址？

### PC版

用戶可以進入錢包頁面，並點擊右上角的「地址」。

<figure><img src="../../../.gitbook/assets/image (1234).png" alt=""><figcaption></figcaption></figure>

選擇幣種，即可查看你現有錢包於這個加密貨幣下生成的地址。你可以透過標籤分辨哪個地址是你的預設付款及預設收款地址。目前一共有5種標籤：

* 默認收款：此地址為默認收款地址
* 默認付款：此地址為默認付款地址
* 普通地址：此地址為普通的BTC地址
* 隔離見證(兼容)：此地址格式為隔離見證（兼容）
* 隔離見證(原生)：此地址格式為隔離見證（原生）

<figure><img src="../../../.gitbook/assets/image (1235).png" alt=""><figcaption></figcaption></figure>

如需新增地址可按右上加號，選擇隔離見證（兼容）或隔離見證（原生）地址，選擇完成後可以輸入新地址的別名。

<figure><img src="../../../.gitbook/assets/image (1236).png" alt=""><figcaption></figcaption></figure>

如需設置默認收款或付款地址，則可以把鼠標放到地址，按「更多」再設定成預計付款／收款地址。

<figure><img src="../../../.gitbook/assets/image (1237).png" alt=""><figcaption></figcaption></figure>

設置完成後，用戶也可在收款的地方看到此地址的格式。

<figure><img src="../../../.gitbook/assets/image (1238).png" alt=""><figcaption></figcaption></figure>

### 手機版

先於底導航欄轉到錢包頁面，然後選擇你需要查看的貨幣

<figure><img src="../../../.gitbook/assets/image (662).png" alt="" width="375"><figcaption></figcaption></figure>

\
\
進入貨幣頁面後點入「地址」進入地址頁面

<figure><img src="../../../.gitbook/assets/image (663).png" alt="" width="375"><figcaption></figcaption></figure>

按進去後可以查看該幣種在此錢包下現有的地址，同時可透過標籤辨認地址格式及是否默認收款／付款使用的地址。

* 默認收款：此地址為默認收款地址
* 默認付款：此地址為默認付款地址
* 普通地址：此地址為普通的BTC地址
* 隔離見證(兼容)：此地址格式為隔離見證（兼容）
* 隔離見證(原生)：此地址格式為隔離見證（原生）

<figure><img src="../../../.gitbook/assets/image (664).png" alt="" width="274"><figcaption></figcaption></figure>

可點擊「新增BTC地址」選擇新增地址，選擇類型後可以然後為新地址輸入別名<br>

<figure><img src="../../../.gitbook/assets/image (665).png" alt=""><figcaption></figcaption></figure>

如需設置收款／付款地址，則可以點擊想要設定的地址，然後於功能表中選擇設置為收款／付款地址。

<figure><img src="../../../.gitbook/assets/image (666).png" alt="" width="275"><figcaption></figcaption></figure>

設置完成後也可到收款的頁面查看地址及其格式。

<figure><img src="../../../.gitbook/assets/image (667).png" alt="" width="280"><figcaption></figcaption></figure>
