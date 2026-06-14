---
name: e2e-payment-test
description: 花漾生活電商「下單到付款」端對端（E2E）測試。透過 Playwright MCP 自動跑完：登入 → 加入購物車 → 結帳 → 綠界金流（網路 ATM / 臺灣土地銀行）→ 土銀模擬付款 → 返回商店確認訂單「已付款」，並在最後截圖存證。觸發時機：(1) 使用者說「E2E 測試」「端對端測試」「跑結帳流程」「測試金流」「測試綠界」「測試下單」「payment test」, (2) 想驗證購物車 / 結帳 / ECPay 付款串接是否正常。
---

# 結帳付款 E2E 測試（花漾生活 × 綠界金流）

用 Playwright MCP 自動跑完整條「下單到付款」流程，最後**必須**截圖存證。

## 前置條件

1. **伺服器需在 3001 埠運作**。先確認：

   ```bash
   curl -s -o /dev/null -w "%{http_code}" http://localhost:3001/
   ```

   - 回傳 `200` → 已啟動，直接開始。
   - 回傳 `000` / 連不上 → 需啟動伺服器。
   - ⚠️ **沙箱注意**：沙箱開啟時，由 Claude 執行 `node server.js` 會在 `listen 0.0.0.0:3001` 觸發 `EPERM`。兩種解法：
     - 請使用者在輸入框用 `! npm run dev:server` 自行啟動（推薦，不碰沙箱）。
     - 或經使用者同意後，以停用沙箱方式背景啟動 `npm run dev:server`。
   - 注意：Claude 沙箱內的 `curl` 連 localhost 可能被擋而回傳 `000`，但 Playwright 瀏覽器在沙箱外，伺服器有起來就能正常連線。

2. **測試帳號**（預設，可由使用者覆寫）：
   - 帳號：`admin@hexschool.com`
   - 密碼：`12345678`

## 測試步驟

> Playwright MCP 操作小抄：`browser_type` / `browser_click` / `browser_select_option` 的目標參數叫 **`target`**（不是 `ref`），值用 `browser_snapshot` 取得的 ref 或 CSS selector。每步操作後用 `browser_snapshot` 取得最新 ref，不要沿用舊 ref。

### (a) 登入

1. `browser_navigate` 到 `http://localhost:3001/login`
2. `browser_snapshot` 取得欄位 ref
3. Email 欄填 `admin@hexschool.com`、密碼欄填 `12345678`
4. 點表單內的「登入」按鈕
5. 驗證：導回首頁、導覽列出現「Admin / 後台管理 / 登出」即登入成功

### (b) 加入商品到購物車

1. 在首頁「精選推薦」任一商品點「加入購物車」
2. 驗證：導覽列購物車出現數量徽章（如「購物車 1」）

### (c) 進行結帳

1. `browser_navigate` 到 `http://localhost:3001/cart`
2. 點「前往結帳」
3. 在結帳頁填收件資訊（缺一不可，否則無法送出）：
   - 收件人姓名：`測試管理員`
   - Email：`admin@hexschool.com`
   - 收件地址：`台北市中正區重慶南路一段 122 號`
4. 點「確認送出訂單」→ 會轉跳綠界測試金流頁 `payment-stage.ecpay.com.tw`

### (d) 綠界金流：網路 ATM × 臺灣土地銀行

> 重點對應：題目的「ATM 網路交易」= 付款方式清單裡的 **「網路ATM」(WebATM)**，不是「ATM虛擬帳號」。

1. **(d-1)** 在付款方式清單點「網路ATM」
2. **(d-2)** 出現「選擇銀行」下拉，用 `browser_select_option` 選「台灣土地銀行」（即臺灣土地銀行）
3. 點「前往付款」→ 會跳出 simplert 提醒視窗（「將跳轉至銀行頁面」）
4. **關鍵**：此提醒視窗會擋住點擊，且 `#btnClose` / `#WebATMPaySubmit` 在頁面上有多個同 id 元素。請用 **role 定位點可見的那顆「關閉」**（`getByRole('button', { name: '關閉' })`）。點下去會觸發轉跳到土銀模擬頁 `pay-stage.ecpay.com.tw/MockMPPost/LandWebAtm`
5. 土銀模擬頁已預填成功結果（`RC=0`、`MSG=交易成功`、`CurAmt` = 訂單金額）。點 **「Save」** 送出
6. 轉跳綠界「付款成功」頁，點「返回商店」→ 回到 `http://localhost:3001/orders/{id}`

### 驗證結果

訂單詳情頁應顯示：
- 「付款成功！感謝您的購買。」
- 訂單狀態：**已付款**
- 付款方式：網路ATM
- 金額與商品與下單一致

## 結束：截圖存證（必做）

測試完成後，**一定要**截圖：

1. 停在訂單詳情成功頁，用 `browser_take_screenshot`（`fullPage: true`）
2. 檔名帶當天日期（先 `date +%Y%m%d` 確認台北時間），例如 `e2e-order-success-YYYYMMDD.png`
3. Playwright MCP 預設會把截圖存到輸出目錄（工作區根）。請把它 `cp` 進專案的 `docs/e2e-screenshots/` 保存（此資料夾可寫；勿存進 `.claude/skills/`，沙箱會擋該路徑的 Bash 寫入）
4. 用 `Read` 開啟該 png 確認畫面正確，並在回覆中附上截圖與測試結果摘要表

## 已知雷點（前車之鑑）

- **MCP 工具參數是 `target` 不是 `ref`**。
- **綠界提醒視窗**用 role 點「關閉」才會繼續，硬點 `#WebATMPaySubmit` 會被 modal 攔截而 timeout。
- **同 id 多元素**：綠界頁每個付款分頁都有一份 `#btnClose`，務必用「可見 + role/name」定位。
- **沙箱**：伺服器啟動會 `EPERM`，建議用 `! npm run dev:server`；`.claude/skills/` 路徑 Bash 無法寫入。

## 可調整參數

- 商品：預設挑精選推薦第一個，可指定其他商品。
- 帳密、收件資訊：可由使用者覆寫。
