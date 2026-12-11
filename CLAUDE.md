# Async

先讀 `Assets/Plugins/Ciza/Async/Async/_ReadMe/_Index.md`。

- 加功能或修 Bug 前，讀 `_ReadMe/Feature/Architecture.md`。
- 改動屬於 Breaking change（定義見 `Feature/Architecture.md` 第 6 節）時，在 `_ReadMe/Changelog.md` 加一筆並附遷移方式。公開簽名變更會影響所有引用本套件的程式，影響範圍很大。
- 改到 Host 會用到的 API 時，同步更新 `_ReadMe/Usage.md`。

## Unity Skills

- 寫或改 Unity 程式前，先載入 `unity:using-unity` skill。
- 編譯、跑測試、進 Play Mode、截圖時，載入 `unity-pipeline` skill，用 `unity command ...` 操作（Unity CLI 與 `com.unity.pipeline` 於 2026-12-10 確認）。
