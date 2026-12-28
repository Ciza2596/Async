# Async Changelog

> 狀態：Ongoing
> 套件：`com.ciza.async`
> 新的在上。`package.json` 版本一直是 `0.0.1`，以「日期（commit）」標示。
> Breaking change 一定附遷移方式。

---

## 2026-12-10 (未發佈)

> 摘要：註解修正與文件；`0cbb3767` 之後的全部變更。

鎖定之後沒有新 commit，只有未 commit 的改動。公開 API 與行為不變，沒有 Breaking。

### 修正

- `ToAwaitable<T>` 的 XML 註解原寫「轉成 .NET task」，改為實際行為（轉成無回傳值的 `Awaitable`，丟棄結果）。
- `ThenAsync` 多載的 `<inheritdoc cref="Then"/>` 指向已不存在的 `Then`，改指向 `ThenAsync(Awaitable, Action)`。
- `AsyncPooledObject<T>` 重複的 `<summary>` / `<remarks>` 移除。

### 文件

- 新增 `_ReadMe/`（`_Index.md`、`Usage.md`、`Feature/Architecture.md`、`Changelog.md`、`Fixed/`）；註解修正的細節見 `Fixed/Done/20261210_ReadMeBugFix.md`。

## 2026-11-22 (0cbb3767)

> 摘要：命名整理。

- 內部欄位改名以符合 Coding Style（`cs` → `COMPLETION_SOURCE`、`pool` → `POOL`、`lastReturned` → `_lastReturned`），並把 target-typed `new()` 改成完整型別。
- 公開 API 與行為不變。`AsyncCollectionPool<,>.POOL` 是 `internal`，不影響 Host。

## 2026-05-05 (b54fd70)

> 摘要：AsyncToken / AsyncSource 調整；範圍 `127a69b` → `b54fd70`。

- **Breaking**：`AsyncSource.Completed` 改名為 `IsComplete`。
  - 遷移：呼叫端改用 `IsComplete`。
- **Breaking**（推測影響小）：`AsyncSource` / `AsyncSource<T>` 的公開成員改為 `virtual`，`Result` 的 setter 改為 `protected`；建構子 `AsyncSource(bool completed = false)` 拆成無參數與 `AsyncSource(bool isCompleted)` 兩個。
  - 遷移：一般呼叫端不需改。用具名參數 `completed:` 的地方改為 `isCompleted:`。
- `AsyncToken` 的選擇性參數拆成多載（`ThrowIfCanceled()` / `ThrowIfCanceled(Object)` 等、建構子），呼叫端寫法不變；加上 `[Preserve]`。
- 新增：`CancellationToken` 隱式轉換為 `AsyncToken`。
- `WaitCompletionAsync` / `WaitResultAsync` 拆成無參數與帶 `AsyncToken` 兩個多載。

## 2026-02-02 (043ce4b)

> 摘要：初版；範圍 `ea659f7` → `043ce4b`。

- 建立套件：`AsyncToken`、`Async`、`AsyncSource`、例外型別、`AsyncObjectPool` / `AsyncListPool`。
- **Breaking**（86cb4be）：`Async` 的方法加上 `Async` 後綴：`Then` → `ThenAsync`、`ToBackground` / `ToMain` → `ToBackgroundAsync` / `ToMainAsync`、`EndOfFrame` / `NextFrame` / `Frames` / `Delay` / `DelayUnscaled` / `While` / `Until` / `All` / `Any` → 加 `Async`。
  - 遷移：呼叫端改用新名稱。
