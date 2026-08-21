# 亞洲，生活：黎明時光

3D 步行探索遊戲。失憶的韓國人崔載元，靠著一張機票、一支手機、一個背包，在東京一間跨國合租房子裡，透過重新認識五個陌生人（包括他自己），一點一點拼回「我是誰」。

《亞洲，生活》系列首部曲・東京篇。設計文件與章節細綱見 [`docs/design/`](./docs/design/)。

---

## 技術棧

- **引擎**：Unity（建議 2022 LTS 版本，目前最新的 LTS，穩定且 Asset Store 相容性最好）
- **敘事/對話**：建議使用 [Ink](https://www.inklestudios.com/ink/)（免費、專為非工程師設計的分支劇本語言）搭配 Unity 的 [ink-unity-integration](https://github.com/inkle/ink-unity-integration) 外掛
- **美術**：半寫實風格，參考《Perfect Days》《Past Lives》《Minari》《Season: A Letter to the Future》《Life is Strange》系列 — 詳見設計文件第 9 節

## 目前狀態

這個 repo 目前只有專案骨架跟設計文件，**還沒有實際的 Unity 專案檔案**（`Assets/`、`ProjectSettings/` 等）。因為這些檔案需要透過 Unity Editor 本身建立才會正確，用手動方式偽造容易出錯，所以第一步請照下面的步驟操作：

### 開始開發的步驟

1. 安裝 [Unity Hub](https://unity.com/download)，透過 Unity Hub 安裝一個 **2022 LTS** 版本的 Unity Editor
2. 把這個 repo clone 到本機
3. 在 Unity Hub 裡選「Open」→「Add project from disk」，選擇這個 repo 的資料夾
4. 建立專案時選擇 **3D (URP)** 樣板（Universal Render Pipeline，適合半寫實風格、效能也比內建管線好）
5. Unity 會自動產生 `Assets/`、`ProjectSettings/`、`Packages/` 等資料夾——這些之後都要一起 commit 進 repo（`Library/`、`Temp/` 等已經在 `.gitignore` 裡排除，不用管）
6. 照下面的建議資料夾結構，在 `Assets/` 底下建立子資料夾

### 建議的 Assets 資料夾結構




## 設計文件

- [`docs/design/gdd.md`](./docs/design/gdd.md) — 完整遊戲設計文件（世界觀、角色卡、核心機制、章節大綱）
- [`docs/design/chapters/`](./docs/design/chapters/) — 九個章節的詳細場景細綱（序章、第一～七章、終章）

這些文件會跟 [yi-blog](https://github.com/qiting930512-del/yi-blog) repo 裡的 `game-design/` 保持同步（那裡是原始創作討論/迭代的地方）。
