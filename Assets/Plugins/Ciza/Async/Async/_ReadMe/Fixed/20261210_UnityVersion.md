# Unity Version

> 狀態：Proposal
> 套件：`com.ciza.async`

## 問題

`package.json:6-7` 宣告 `"unity": "2022.2"`、`"unityRelease": "1f1"`。但套件全面使用 `UnityEngine.Awaitable` 與 `AwaitableCompletionSource`，這兩者要 Unity 2023.1 以上才有。在 2022.x 安裝時 UPM 不會擋，會直接出現編譯錯誤。

本 repo 的開發版本為 6000.3.11f1，已知 Host 也是 Unity 6。

## 為什麼要改

- `package.json` 的最低版本是 UPM 判斷相容性的依據，寫錯會讓不相容的專案也能安裝。
- 依賴本套件的其他 Ciza 插件也以 Unity 6 開發。

## 修法選項

| 選項 | 內容 | 評估 |
|---|---|---|
| A | `"unity": "2023.1"`，`unityRelease` 移除或設為 `0f1` | 對齊 `Awaitable` 的實際最低需求 |
| B（建議） | `"unity": "6000.0"`，`unityRelease` 移除 | 對齊實際開發與測試版本；2023.x 未測試過 |

建議 B：只宣告實際驗證過的版本。若之後要支援 2023.x，再實測後下修。

## 是否 Breaking

不改任何程式碼與 API。只影響「Unity 低於新版本的專案」能否安裝，而這些專案目前本來就無法編譯，所以沒有實際的使用者受影響。Changelog 標 **Changed** 即可。

## 對 Host 的影響

無。已知 Host 為 Unity 6，符合任一選項。

## 驗證

- 本 repo 的 Unity 專案重新整理 Package，確認沒有相容性警告。
- Host 更新鎖定 hash 後，Package Manager 不出現版本警告。
