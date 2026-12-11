# Async

> 狀態：Done
> 套件：`com.ciza.async`
> Namespace：`CizaAsync`
> Repo：`Ciza2596/Async`
> 類型：執行期
> 依賴：無。

## 文件

| 文件 | 用途 | 狀態 |
|---|---|---|
| `Usage.md` | `AsyncToken`、`Async` 工具、`AsyncSource`、物件池的用法（給 Host） | Done |
| `Feature/Architecture.md` | 結構與改動規則（給維護者） | Draft |
| `Changelog.md` | 版本變更與遷移 | Ongoing |
| `Fixed/` | 一次性修改文件（註解修正、Unity 版本、Rent boxing、重複歸還檢查） | Ongoing |

## 插件用途

以 Unity `Awaitable` 為基礎的非同步基礎設施：`AsyncToken` 取消 / 提早完成、`Async.Completed` / `Forget` / `AllAsync` 等工具、`AsyncSource` 訊號源與 List / 物件池。幾乎所有 Ciza 插件都依賴它。

## 何時開 Usage.md

- 寫或改任何回傳 `Awaitable` 的 `*Async` 方法，不確定 `AsyncToken` 怎麼傳、怎麼檢查
- 用到 `Async.Completed`、`Forget()`、`Async.AllAsync`、`Async.NextFrameAsync`、`AsyncSource`、`AsyncListPool`
- 編譯錯誤或例外出現 `CizaAsync`、`AsyncOperationCanceledException`

## 何時開 Feature/Architecture.md

- 要修改本套件的程式、修 Bug、加 API
- 要改 `AsyncToken` 或 `Async` 的公開簽名（影響所有 Ciza 插件）

## 觸發關鍵字

Awaitable、AsyncToken、取消、Cancel、Completion、Forget、AllAsync、AnyAsync、NextFrame、Delay、Pool、Rent

## 命名空間關鍵字

`CizaAsync`

## Installer 關鍵字

無。

## Manager / Handler 關鍵字

`AsyncToken`、`Async`、`AsyncSource`、`AsyncSource<T>`、`AsyncObjectPool<T>`、`AsyncListPool<T>`、`AsyncPooledObject<T>`

## 外部服務關鍵字

無。

## 常見錯誤 / 症狀關鍵字

`AsyncOperationCanceledException`、`AsyncOperationDestroyedException`、「Specified token is not canceled.」、await 同一個 Awaitable 兩次、`Forget` 的例外沒傳回呼叫端

## 不屬於這裡

- UniTask、`System.Threading.Tasks` 的一般用法
- 各插件自己的 `*UnloadAssetAsync` / `*ReleaseAsync` 生命週期規則（看該插件的文件）
