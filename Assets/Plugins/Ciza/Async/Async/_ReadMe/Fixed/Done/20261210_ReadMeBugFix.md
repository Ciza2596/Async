# ReadMe Bug Fix

> 狀態：Done（完成日期 2026-12-11，313ff49）。驗證：2026-12-28 逐項核對，修正都在目前的程式中；下文「待做」的 Unity 實測沒有執行紀錄。
> 套件：`com.ciza.async`

撰寫 `_ReadMe/` 時發現的 XML 註解與實際行為不符之處。只改註解，公開 API 與執行期行為不變。

## 修正項目

| # | 要改什麼 | 為什麼 | 怎麼改 |
|---|---|---|---|
| 1 | `ToAwaitable<T>` 的 `<summary>` | 原寫「Converts the awaitable to a standard .NET task.」，實際是把 `Awaitable<T>` 轉成無回傳值的 `Awaitable`（從 `ToTask` 複製過來的註解） | `Script/Runtime/Async.cs:331` 改為「Converts the awaitable with result to an awaitable without result, discarding the result.」 |
| 2 | `ThenAsync` 多載的 `<inheritdoc cref="Then"/>` | 2026-02-02（86cb4be）`Then` 改名為 `ThenAsync` 後，cref 指向不存在的方法 | `Script/Runtime/Async.cs:85`、`:92`、`:99`、`:106` 改為 `<inheritdoc cref="ThenAsync(Awaitable, Action)"/>` |
| 3 | `AsyncPooledObject<T>` 的 XML 註解 | `<summary>` / `<remarks>` 重複兩次 | `Script/Runtime/AsyncPool/AsyncObjectPool/AsyncPooledObject.cs:5-9` 刪除重複的一組 |

## 驗證

已做：

- `dotnet build`：未執行，本機沒有 `dotnet`。
- grep 確認 `ThenAsync(Awaitable, Action)` 多載存在，其餘 `cref` 都有對應成員。
- `git diff` 只有上述兩個 .cs 檔的註解行（+5 / −10）。

待做（Unity 內）：

- 開啟本 repo 的 Unity 專案，確認編譯通過、Console 沒有新的 XML doc 警告（CS1574 等）。
- IDE 內滑過 `ThenAsync` 多載與 `ToAwaitable`，確認顯示的說明正確。

## 完成條件

1. Unity 編譯與實測通過。
2. 已 commit。
3. 狀態改為 `Done`，寫上完成日期與 commit。
4. 搬到 `Fixed/Done/`（保留檔名）。
