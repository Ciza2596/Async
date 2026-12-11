# Rent Boxing

> 狀態：Proposal
> 套件：`com.ciza.async`

## 問題

`Script/Runtime/Async.cs:133`、`:139`：

```csharp
public static IDisposable Rent(out List<Awaitable> tasks)
public static IDisposable Rent<T>(out List<Awaitable<T>> tasks)
```

內部回傳的是 `AsyncPooledObject<T>`（`readonly struct`），但回傳型別宣告為 `IDisposable`，struct 會被 boxing，每次呼叫都在 heap 配置。
`AsyncPooledObject<T>` 的註解特別寫了「`using` 內不會 box」，這個好處在 `Async.Rent` 被抵銷了。池化本來就是為了避免配置。

## 修法選項

| 選項 | 內容 | 評估 |
|---|---|---|
| A（建議） | 回傳型別改為 `AsyncPooledObject<List<Awaitable>>` / `AsyncPooledObject<List<Awaitable<T>>>` | 最小修改；`using (Async.Rent(out var tasks))` 寫法不變，重新編譯即可 |
| B | 保留現有方法，另加非 boxing 的新方法 | 不 Breaking，但 API 重複 |
| C | 不改，文件註明改用 `AsyncListPool<Awaitable>.Rent(out ...)` | 現狀 |

## 是否 Breaking

選項 A 屬 **Breaking**（公開方法回傳型別改變）：

- 原始碼層級：只用 `using (Async.Rent(out ...))` 或 `var d = Async.Rent(...)` 的呼叫端不用改；把回傳值存進 `IDisposable` 變數或欄位的也不用改（struct 可隱式轉 `IDisposable`，但會照舊 boxing）。
- 二進位層級：已編譯的 DLL 參考到舊簽名會失效，需重新編譯（UPM 原始碼套件不受影響）。
- 遷移：一般不需改程式碼；若有明確寫 `IDisposable x = Async.Rent(...)` 而想避免配置，改用 `var`。

## 對 Host 的影響

無。已知 Host 與其 `Library/PackageCache` 下的其他 Ciza 插件都沒有呼叫 `Async.Rent`、`AsyncListPool`、`AsyncObjectPool`（2026-12-10 grep）。

## 驗證

- Unity 編譯通過。
- Profiler 或 `GC.GetAllocatedBytesForCurrentThread()` 比對修改前後，`using (Async.Rent(out var tasks)) {}` 不再配置。
