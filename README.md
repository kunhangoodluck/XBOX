# 手把 → iPad → micro:bit 測試版

目標：確認「藍牙手把 → iPad（Bluefy 瀏覽器）→ micro:bit」整條路通不通。
micro:bit 只顯示箭頭，還沒接馬達。

## 檔案

| 檔案 | 用途 |
|---|---|
| `gamepad-microbit.html` | iPad 用的網頁（單檔、無外部連結、繁中介面） |
| `microbit-makecode.js` | micro:bit 程式，貼到 MakeCode 的 JavaScript 分頁 |

## 指令格式（之後接馬達也用這套）

網頁送出一個字母加換行：`U` 上、`D` 下、`L` 左、`R` 右、`S` 停止。
只有方向改變時才送一次，不會連續塞爆藍牙。放開按鍵會送 `S`。

---

## 一、準備 micro:bit

1. 開 https://makecode.microbit.org ，新增專案。
2. 左邊積木區最下面「擴充功能」→ 搜尋 `bluetooth` → 加入。
   MakeCode 會說 bluetooth 和 radio 不能並存，選「移除 radio」。
3. **改配對模式**：右上角齒輪 ⚙ → 「專案設定」（Project Settings）→ 選
   **No Pairing Required: Anyone can connect via Bluetooth** → 儲存。
   不改的話，iPad 連線時會跳出配對要求，常常失敗。
4. 上方切到「JavaScript」分頁，全部刪掉，貼上 `microbit-makecode.js` 的內容，再切回「積木」確認沒有紅字。
5. 下載並燒錄到 micro:bit（V1、V2 都可以）。開機後螢幕顯示 ✕ = 等待連線。

### 積木版長這樣（給學生看或自己拼）

- 「當開機時」：`藍牙 啟動 UART 服務`、`顯示圖示 ✕`
- 「藍牙 連線時」：`顯示圖示 ✔`、`暫停 300 毫秒`、`清空螢幕`
- 「藍牙 斷線時」：`顯示圖示 ✕`
- 「藍牙 收到資料 分隔符號 換行」：
  變數 cmd = `藍牙 讀取資料直到 換行` 的第 1 個字，
  `如果 cmd = "U"` → `顯示箭頭 北`；`"D"` → 南；`"L"` → 西；`"R"` → 東；`"S"` → `清空螢幕`

## 二、準備 iPad

1. App Store 安裝免費的 **Bluefy – Web BLE Browser**。（Safari 不支援網頁藍牙，一定要用 Bluefy。）
2. 「設定 → 藍牙」配對遊戲手把：
   - PS4/PS5 手把：同時按住 **PS + Share（PS5 是 Create）** 到燈號快閃。
   - Xbox 手把：開機後按住上方的**配對鍵**到 X 燈快閃。
   - **micro:bit 不要在這裡配對**，它是在網頁裡連的。
3. 把 `gamepad-microbit.html` 放到 **https** 網址（見下方「放哪裡」），用 Bluefy 打開。

## 三、測試

1. 看網頁「1. 環境檢查」三個燈都是綠的。
2. 按「🔗 連線 micro:bit」→ 清單選 `BBC micro:bit [xxxxx]` → micro:bit 顯示 ✔ 後清空。
3. 按住網頁下方的**備援箭頭** → micro:bit 顯示同方向箭頭，放開清空。→ 這證明「iPad → micro:bit」藍牙段通了。
4. 按一下手把任意鍵（iPad 要有按鍵動作才會讓網頁看見手把）→「3. 遊戲手把」變綠、按鍵格會亮。
5. 用十字鍵或左搖桿 → micro:bit 顯示箭頭。→ 這證明「手把 → 網頁」也通了。

---

## 放哪裡（網頁藍牙一定要 https）

- **最穩：GitHub Pages**（你的 nantunstuday 已經在用）：把 html 上傳到那個 repo，用 `https://….github.io/…/gamepad-microbit.html` 開。
- NAS 的 `http://192.168.0.4/…` 是 http，網頁藍牙通常會被擋（環境檢查第一個燈會變紅）。若 NAS 有開 https 可以試。
- 用 Claude 的網頁連結開大概不行：頁面在 Claude 的框架裡，又要在 Bluefy 登入 Claude，藍牙很可能被擋。

## 常見問題

| 狀況 | 可能原因 / 怎麼做 |
|---|---|
| 「不支援網頁藍牙」 | 用的是 Safari 或其他 App，改用 Bluefy |
| 「不是 https」 | 換成 https 網址（見上） |
| 清單裡找不到 micro:bit | micro:bit 沒燒新程式、沒顯示 ✕；或 iPad 設定裡曾配對過 micro:bit → 到 iPad 藍牙設定「忘記此裝置」；拔電重開 micro:bit |
| 連上馬上斷 / 跳配對 | 專案設定沒改成 No Pairing Required，改完重新燒錄 |
| 備援箭頭有效，手把沒反應 | 先按手把任一鍵；再看偵錯紀錄有沒有「偵測到手把」。都沒有 = Bluefy 讀不到手把 → 回報給我，改走 Swift Playgrounds 方案 |
| 手把有亮燈但方向錯 | 回報偵錯紀錄裡的手把名稱和 mapping，我調按鍵對應 |
| 偵錯紀錄有「送出失敗」 | 截圖給我 |

## 還沒驗證的部分（誠實說明）

雲端只做了語法檢查和「假手把」模擬測試。以下只能你在 iPad 上實測：
Bluefy 能不能讀到手把（最大的未知數）、真實藍牙連線、MakeCode 編譯是否順利、多台 iPad 同時連不同 micro:bit。
