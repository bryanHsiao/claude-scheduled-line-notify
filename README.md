# 一段 prompt，怎麼變成一則 LINE 通知

每天早上 8:55，Claude 的排程任務會自動查行事曆、抓請假資料、做成卡片，再推到 LINE 群組。沒有自己架主機，也沒有一支固定的程式，只有一段用中文寫的 prompt。

這個專案把中間發生的每一步拆開來看，有影片版和圖文版，打開網頁就能看，不用安裝。

## 先看影片

[![動畫影片畫面：左邊是 prompt，中間是 Claude 下指令的雲端電腦，右邊是收到通知的 LINE 群組](preview.png)](https://bryanhsiao.github.io/claude-scheduled-line-notify/play.html)

**[▶ 播放動畫影片](https://bryanhsiao.github.io/claude-scheduled-line-notify/play.html)**（約 2 分鐘，中文配音加字幕）

第一次接觸的話，建議先看這個。影片在網頁上播放，可以切換男女聲、調整速度、跳章節。

## 再看圖文版

**[📖 打開完整圖文版](https://bryanhsiao.github.io/claude-scheduled-line-notify/)**（GitHub Pages）

| 章節 | 內容 |
|---|---|
| 先懂原理 | Claude 不會傳 LINE，但它會寫指令 |
| 流程圖 | 切換 5 種情境，看它各走哪條路：沒人請假、有人請假、放假、請假系統連不上、LINE 額度用完 |
| 逐步拆解 | 你寫的每一句規則，變成了什麼指令 |
| prompt 怎麼寫 | 完整的 prompt，以及它為什麼有效 |
| 容易踩的坑 | 金鑰放哪裡、群組推播怎麼計費、失敗時怎麼通知 |
| 自己做一個 | 建立步驟，和可以直接複製的 prompt 範本 |

## 整個流程

```mermaid
flowchart TD
    A["8:55 Anthropic 的排程系統觸發"] --> B["開一台雲端電腦，把 prompt 交給 Claude"]
    B --> C{"今天要上班嗎？"}
    C -- 放假 --> Z["安靜結束，不推播"]
    C -- 上班 --> D["抓今天的請假資料，失敗就重試"]
    D -- 拿到資料 --> E["做成卡片，算出防重複的鑰匙"]
    E --> F["推播到 LINE 群組"]
    D -- 重試後仍失敗 --> G["送警告卡片到管理群組"]
    F -- 額度用完 --> H["改寄 Email 通知管理者"]
```

## 想自己做一個

需要準備：

- 可以使用排程任務的 Claude 帳號
- LINE 官方帳號，並啟用 Messaging API
- 一個能從外網連到的資料來源

步驟和 prompt 範本在圖文版的[自己做一個](https://bryanhsiao.github.io/claude-scheduled-line-notify/#diy)。換掉資料來源和條件，同樣的做法也能拿來監控庫存、網站狀態或匯率。

> [!WARNING]
> 不要把填好 LINE 權杖或密碼的 prompt 放進公開的 repo。

## 檔案

| 檔案 | 用途 |
|---|---|
| `index.html` | 圖文版 |
| `play.html` | 動畫影片版 |
| `play-female.m4a`、`play-male.m4a` | 女聲和男聲配音，要和 `play.html` 放在同一個資料夾 |
| `preview.png` | 這份 README 的封面圖 |

下載整個專案後，直接用瀏覽器打開 `index.html` 或 `play.html` 也能看。
