# Async Usage

> 狀態：Done
> 套件：`com.ciza.async`
> 讀者：使用本套件的專案（Host）與其他 Ciza 插件。只寫怎麼呼叫；內部結構見 `Feature/Architecture.md`。
> 在 Host 的位置：`Library/PackageCache/com.ciza.async@*/`，**唯讀**。要改套件請到 repo `Ciza2596/Async`。

## 目錄

1. [概觀](#1-概觀)
2. [必守規則](#2-必守規則)
3. [Installer](#3-installer)
4. [生命週期](#4-生命週期)
5. [主要 API](#5-主要-api)
6. [存讀檔](#6-存讀檔)
7. [製作資料](#7-製作資料)
8. [慣例](#8-慣例)
9. [不要直接呼叫](#9-不要直接呼叫)
10. [已知限制](#10-已知限制)

---

## 1. 概觀

以 Unity `Awaitable` 為基礎的非同步工具。幾乎所有 Ciza 插件的 `*Async` 方法都用 `AsyncToken` 當取消參數。

| 元件 | 說明 |
|---|---|
| `AsyncToken` | 取消 / 提早完成的 token（`readonly struct`），取代 `CancellationToken` |
| `Async` | 靜態工具與擴充方法：`Completed`、`Forget`、`AllAsync` / `AnyAsync`、等待影格 / 時間 / 條件 |
| `AsyncSource` / `AsyncSource<T>` | 手動標記完成、讓別人 await 的訊號源 |
| `AsyncOperationCanceledException` / `AsyncOperationDestroyedException` | `AsyncToken` 取消時拋出的例外 |
| `AsyncObjectPool<T>` / `AsyncListPool<T>` | 物件池、List 池 |

Namespace 只有一個：`CizaAsync`。沒有子套件、沒有 Editor、沒有 ScriptableObject。

---

## 2. 必守規則

### `AsyncToken` 的兩種狀態

| 狀態 | 來源 | 意義 | `EnsureNotCanceledOrCompleted()` |
|---|---|---|---|
| Canceled | `CancellationToken` 已取消 | 中止，丟棄結果 | 拋 `AsyncOperationCanceledException` |
| Completed | `CompletionToken` 已取消，且未 Canceled | 盡快結束，但結果有效 | 回傳 `false`（不拋） |
| 都沒有 | — | 繼續 | 回傳 `true` |

- `AsyncToken.NONE`、`default(AsyncToken)`、`new AsyncToken()` 三者等價：永不取消。
- `CancellationToken` 可隱式轉成 `AsyncToken`（只有 Cancellation，沒有 Completion）。

### Awaitable 只能 await 一次

- Unity 的 `Awaitable` 會被回收重用。**不要快取 `Async.Completed` 或 `Async.Result(x)` 的回傳值再 await 第二次**；每次需要時重新取用。
- 同理，同一個 `Awaitable` 不要同時交給 `AllAsync` 又自己 await。

### `Forget()` 只吞取消

- `Forget()` 只 catch `OperationCanceledException`（含 `AsyncOperationCanceledException`）。其他例外會從 `async void` 拋出，出現在 Console，**不會傳回呼叫端**。

---

## 3. Installer

本套件沒有 Installer、沒有 ConfigGroup、沒有 Host 要實作的介面。在 asmdef 引用 `Async` 即可使用。

---

## 4. 生命週期

本套件沒有 Host 要呼叫的 Tick / Render 入口，也沒有初始化步驟。
等待類 API（`NextFrameAsync`、`DelayAsync`、`AsyncSource.WaitCompletionAsync` 等）由 Unity 的 `Awaitable` 每幀推進。

---

## 5. 主要 API

### 實作一個 `*Async` 方法

```csharp
public virtual async Awaitable LoadAssetAsync(string address, AsyncToken asyncToken)
{
    if (!IsInitialized)
        return;                                   // 同步結束：不需要 await 時

    await Async.AllAsync(LoadAAsync(asyncToken), LoadBAsync(asyncToken));
    asyncToken.ThrowIfCanceled();                 // 長流程中間檢查取消
}

public virtual Awaitable UnloadAssetAsync(AsyncToken asyncToken) =>
    Async.Completed;                              // 非 async 方法要回傳已完成的 Awaitable
```

### 檢查 token

| API | 行為 |
|---|---|
| `ThrowIfCanceled()` / `ThrowIfCanceled(obj)` | Canceled 時拋 `AsyncOperationCanceledException`；`obj` 不為 null 但已 Destroy 時拋 `AsyncOperationDestroyedException` |
| `EnsureNotCanceled(obj?)` | 同上，否則回傳 `true` |
| `EnsureNotCanceledOrCompleted(obj?)` | 同上，否則回傳 `!IsCompleted`，適合當 `while` 條件 |
| `IsCanceled` / `IsCompleted` | 只讀狀態，不拋 |

### 已完成的 Awaitable

| API | 用途 |
|---|---|
| `Async.Completed` | 回傳已完成的 `Awaitable`（每次取都是新的，不配置 heap） |
| `Async.Result<T>(value)` | 回傳已完成、帶值的 `Awaitable<T>` |

### 組合與射後不理

| API | 行為 |
|---|---|
| `awaitable.Forget()` | 不等待；取消例外吞掉，其他例外拋到 Console |
| `Async.AllAsync(a, b, ...)` | 等全部完成；有例外時等全部結束後拋出**第一個**。`<T>` 版回傳 `T[]` |
| `Async.AnyAsync(a, b, ...)` | 任一個完成就完成；**其餘不會被取消**，會繼續跑 |
| `ThenAsync(...)` | 完成後接著執行 `Action` / `Func` |
| `ToTask()` / `ToAwaitable()` | 轉成 .NET `Task`；`Awaitable<T>` 轉成無回傳值的 `Awaitable` |

### 等待

都帶 `AsyncToken token = default`。Canceled 時拋例外；Completed 時提早 return，不拋。

| API | 等到 |
|---|---|
| `Async.NextFrameAsync` / `EndOfFrameAsync` | 下一幀 / 本幀結束（只看 Cancellation，不看 Completion） |
| `Async.FramesAsync(n)` | n 幀後 |
| `Async.DelayAsync(TimeSpan)` / `DelayUnscaledAsync` | 經過時間（受 / 不受 `timeScale`），以影格為單位檢查 |
| `Async.UntilAsync(cond)` / `WhileAsync(cond)` | 條件成立 / 不再成立，每幀檢查 |
| `Async.ToMainAsync()` / `ToBackgroundAsync()` | 切到主執行緒 / 背景執行緒 |
| `await resourceRequest` | `Resources.LoadAsync` 可直接 await，取得 `UnityEngine.Object` |

### `AsyncSource`：手動完成的訊號

```csharp
var source = new AsyncSource<int>();
// 等待端
var value = await source.WaitResultAsync(asyncToken);
// 完成端
source.Complete(42);
```

| 成員 | 說明 |
|---|---|
| `Complete()` / `Complete(T)` | 標記完成；已完成時無作用 |
| `IsComplete` / `Result` | 是否完成 / 結果（未完成為 `default`） |
| `WaitCompletionAsync(asyncToken)` / `WaitResultAsync(asyncToken)` | 每幀輪詢直到完成 |
| `Token` | 完成時會被取消的 `CancellationToken` |
| `Reset()` | 先完成目前狀態，再回到未完成 |
| `Dispose()` | 完成並釋放 |

### 物件池

```csharp
using (AsyncListPool<IActor>.Rent(out var actors))
{
    // 使用 actors；離開 using 時清空並歸還
}
```

| API | 說明 |
|---|---|
| `AsyncListPool<T>.Rent()` / `Return(list)` | 手動借還；歸還時 `Clear()` |
| `AsyncListPool<T>.Rent(out list)` | 回傳 `AsyncPooledObject`，`Dispose` 時歸還 |
| `Async.Rent(out List<Awaitable> tasks)` | `AsyncListPool<Awaitable>` 的捷徑，回傳 `IDisposable` |
| `new AsyncObjectPool<T>(factory, options)` | 自訂物件池；`Options` 有 `MinSize`（10）、`MaxSize`（10000）、`OnRent` / `OnReturn` / `OnDrop` |
| `AsyncObjectPool.PoolingEnabled` | 全域開關（給單元測試用）；關閉時 `Rent` 每次 new、`Return` 不做事 |

### 事件

本套件沒有對 Host 公開的事件。

---

## 6. 存讀檔

This plugin does not expose a host-facing save/load/export/import path.

---

## 7. 製作資料

本套件沒有 ScriptableObject、Prefab 或 `CreateAssetMenu`。

---

## 8. 慣例

- 回傳 `Awaitable` 的方法加 `Async` 後綴（例如 `LoadAssetAsync`），最後一個參數是 `AsyncToken asyncToken`。
- 非同步 Template Method：公開入口 `{Name}Async` 負責流程，子類覆寫 `On{Name}Async`。
- 所有建構子加 `[Preserve]`。
- 不需要取消時傳 `AsyncToken.NONE`，不要傳 `CancellationToken`。
- 非 async 的 `Awaitable` 方法回傳 `Async.Completed`，不要寫空的 `async` 方法。

---

## 9. 不要直接呼叫

| 不要 | 改用 |
|---|---|
| `AsyncCollectionPool<,>.POOL`（`internal`） | `AsyncListPool<T>.Rent` / `Return` |
| `new AsyncOperationCanceledException(token)` 傳入未取消的 token（會拋 `ArgumentException`） | `asyncToken.ThrowIfCanceled()` |
| 同一物件 `Return` 兩次（池子不檢查，之後會被借給兩個人） | `using (Rent(out ...))` |

---

## 10. 已知限制

- `Async.Rent` 的回傳型別是 `IDisposable`，`AsyncPooledObject` struct 會被 boxing（有配置）。不想配置時直接用 `AsyncListPool<Awaitable>.Rent(out ...)`。（見 `Fixed/20261210_RentBoxing.md`）
- `AnyAsync` 不會取消其他仍在執行的 Awaitable；需要時由呼叫端自行用 token 取消。
- 物件池沒有加鎖，不要跨執行緒共用。
- 物件池不檢查重複歸還；同一物件 `Return` 兩次，之後會被借給兩個呼叫端（見 `Fixed/20261210_DoubleReturnCheck.md`）。
- `package.json` 的 `"unity": "2022.2"` 低於 `Awaitable` 所需版本（Unity 2023.1+）；實際開發版本為 6000.3。（見 `Fixed/20261210_UnityVersion.md`）
