# Double Return Check

> 狀態：Proposal
> 套件：`com.ciza.async`

## 問題

`Script/Runtime/AsyncPool/AsyncObjectPool/AsyncObjectPool.cs:95-116` 的 `Return(T obj)` 不檢查物件是否已經歸還過。同一物件 `Return` 兩次時：

- 第一次放進 `_lastReturned`，第二次被 `Push` 進 `_pool`（或反之），池中出現兩份同一物件。
- 之後兩次 `Rent` 會把同一個物件借給兩個呼叫端，彼此互相覆寫內容。`AsyncListPool` 的情況是兩邊共用同一個 List，且任一方歸還時 `Clear()` 會清掉另一方的資料。
- `Available` 會大於實際數量，`Rented` 可能變成負數。

錯誤不會立即出現，而是在之後某次借用時造成難以追查的資料錯亂。

## 修法選項

| 選項 | 內容 | 評估 |
|---|---|---|
| A（建議） | 只在 Editor / Development Build 檢查：`#if UNITY_EDITOR \|\| DEVELOPMENT_BUILD`，`Return` 時檢查 `ReferenceEquals(obj, _lastReturned) \|\| _pool.Contains(obj)`，命中則 `Debug.LogError` 並 return | Release 無成本；`Stack.Contains` 是 O(n)，只在開發時付出 |
| B | 一律以 `HashSet<T>`（`ReferenceEqualityComparer`）記錄池中物件 | 每次 Return / Rent 多一次 hash 操作與額外記憶體 |
| C | 不改，文件註明 | 現狀 |

選項 A 的程式碼放在 `PoolingEnabled` 檢查之後、`OnReturn` 之前，避免對重複物件呼叫 `OnReturn`（例如 List 被 `Clear()`）。

## 是否 Breaking

不 Breaking：公開 API 不變。行為上，原本會默默造成資料錯亂的重複歸還，改為在開發環境 LogError 並忽略。Changelog 標 **Behavior**。

## 對 Host 的影響

無。已知 Host 沒有直接使用 `AsyncObjectPool` / `AsyncListPool`（2026-12-10 grep）。

## 驗證

- 新增一段 Editor 測試或暫時的測試腳本：同一 List `AsyncListPool<int>.Return` 兩次，確認出現 LogError，之後連續 `Rent` 兩次拿到不同的 List。
- 一般的 `using (Rent(out ...))` 流程不出現 LogError。
