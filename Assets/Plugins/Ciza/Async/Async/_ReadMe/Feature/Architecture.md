# Async Architecture

> 狀態：Draft。標「推測」的地方待作者確認。
> 套件：`com.ciza.async`
> 讀者：Maintainer。在本 repo 加功能、修 Bug 的人與 AI。Host 的用法見 `Usage.md`。

## 1. 套件組成

| 套件資料夾 | asmdef | namespace | 依賴 |
|---|---|---|---|
| `Async` | `Async`（`autoReferenced: true`） | `CizaAsync` | 無（只有 UnityEngine） |

- 沒有子套件、Editor asmdef、Example、Test asmdef。
- **依賴方向**：其他套件與 Host 可以引用 Async；Async 不可引用任何 Ciza 插件或第三方套件。

## 2. 目錄分層

```text
Script/Runtime/
  Async.cs              靜態工具與 Awaitable 擴充方法
  AsyncToken.cs         readonly struct：Cancellation + Completion 兩個 CancellationToken
  AsyncSource.cs        AsyncSource / AsyncSource<T>
  AsyncExceptions.cs    AsyncOperationCanceledException / AsyncOperationDestroyedException
  AsyncPool/
    AsyncObjectPool/      AsyncObjectPool<T>、AsyncPooledObject<T>
    AsyncCollectionPool/  AsyncCollectionPool<TCollection, TItem>、AsyncListPool<T>
```

**分界原則（推測，依檔案分布）**：根目錄放 async 原語與工具；`AsyncPool/` 放配置相關的池化工具，`Async.Rent` 是兩者唯一的接點。

## 3. 組裝方式

沒有 Installer、service map 或 EventHandler。全部是靜態工具與可直接 new 的型別。

靜態狀態：

| 欄位 | 用途 |
|---|---|
| `Async.COMPLETION_SOURCE`、`ResultSource<T>.SOURCE` | `Completed` / `Result<T>` 共用的 `AwaitableCompletionSource`，取用時 SetResult → 取 Awaitable → Reset |
| `AsyncCollectionPool<,>.POOL` | 每個封閉泛型一個池（`internal`） |
| `AsyncObjectPool.PoolingEnabled` | 全域開關 |

## 4. 主要資料流

### 取消 / 提早完成

```text
呼叫端 AsyncToken(cancellation, completion)
→ 迴圈內 token.EnsureNotCanceledOrCompleted()
   ├ Canceled  → ThrowIfCanceled → AsyncOperationCanceledException
   ├ Completed → 回傳 false → 迴圈結束、正常 return
   └ 其他      → 回傳 true → await Awaitable.NextFrameAsync(token.CancellationToken)
```

`Awaitable.NextFrameAsync` 只收 `CancellationToken`，所以 Completion 只在迴圈檢查點生效。

### `AllAsync`

依序 await 每個 Awaitable（它們在傳入前已開始執行），收集第一個例外，全部結束後以 `ExceptionDispatchInfo` 重新拋出。

### `AnyAsync`

為每個 Awaitable 起一個 `async void Run`，第一個完成者 `TrySetResult` / `TrySetException`；其餘照常跑完。

### 物件池

```text
Rent：_lastReturned → _pool.Pop() → factory()（Total++）→ OnRent
Return：OnReturn → 放 _lastReturned → Available < MaxSize 才 Push，否則 Total-- 並 OnDrop
```

## 5. 擴充點

### 新增等待類工具

- 放在 `Async.cs`，靜態方法，`Async` 後綴，最後一個參數 `AsyncToken token = default`。
- 每幀被呼叫的路徑不要用 `async`/`await` 包一層（避免每幀配置，見 `NextFrameAsync` 的註解）。
- 迴圈內用 `token.EnsureNotCanceledOrCompleted()` 當條件。

### 新增集合池

繼承 `AsyncCollectionPool<TCollection, TItem>`，參考 `AsyncListPool<T>`。

## 6. 改動規則

### Breaking change

所有 Ciza 插件都依賴本套件，**任何公開簽名變更都會連鎖影響其他插件與 Host**。下列改動要記在 `Changelog.md` 並標 **Breaking**：

- 公開方法 / 屬性簽名改變、刪除，或拿掉 `virtual`（`AsyncSource` 的公開成員全是 `virtual`）
- `AsyncToken` 的欄位、建構子、隱式轉換改變
- `Async` 的擴充方法改名（例如 2026-02-02 的 `Then` → `ThenAsync`）
- 例外型別改名或繼承關係改變（呼叫端可能 catch `OperationCanceledException`）
- 資源 `.meta` 的 GUID 改變（尤其 `Async.asmdef.meta`：其他插件的 asmdef 可能以 GUID 引用）

### 不要輕易改

- `Forget()` 只吞 `OperationCanceledException` 的語意：Host 有大量 `.Forget()`
- `Async.Completed` 每次回傳新 Awaitable 的做法（Unity 會回收 Awaitable，快取會出錯）
- `AsyncToken` 為 `readonly struct`，`default` 等同 `NONE`

### 使用端

使用本套件的主專案與其他插件不記在這裡。主專案接觸本套件的檔案（Adapter、Installer）記在各主專案的 `__ReadMe/Reference/PluginDependency.md`。

## 7. 驗證

- 編譯：`unity command script recompile`，再用 `unity command script recompile_status` 確認結果為 `completed` 或 `up_to_date`（Unity CLI 與 `com.unity.pipeline` 1.0.1 於 2026-12-11 確認）。
- 沒有 Test asmdef，也沒有 Example 場景。
- 改完至少讓本 repo 的 Unity 專案（6000.3）編譯通過。
- 改公開簽名時，在 Host 或引用本套件的插件 repo 確認編譯。
- `AsyncObjectPool.PoolingEnabled` 可在單元測試中關閉池化。
