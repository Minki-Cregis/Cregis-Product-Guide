# 為什麼 Solana 地址中有 SOL 餘額，但部分餘額無法歸集？

Solana 鏈上賬户需要根據賬户數據大小維持一定的最低 SOL 餘額，以滿足鏈上存儲要求。這部分餘額通常稱為 Rent-exempt minimum balance（免租最低餘額），可以理解為可退還的賬户存儲押金，而非持續扣除的網絡租金。Cregis 會根據相關預留規則，將部分 SOL 排除在可歸集餘額之外（當前預留金額為 0.00089088 SOL）。

如需瞭解詳細信息，請參考 Solana 官方文檔：

* [賬户結構與存儲餘額説明](https://solana.com/zh/docs/core/accounts/account-structure)
* [賬户基礎知識](https://solana.com/zh/docs/core/accounts)

