# 花漾生活前台頁面改版設計規格

## 概述

花漾生活花卉電商網站全站前台改版，共 8 個頁面。風格定調為「時尚奢華（Luxury Editorial）」，以深森林綠為底色、金色為強調，搭配 Playfair Display 標題字型，打造高端花店質感。

## 設計系統

### 色彩 Tokens

| Token | 色碼 | 用途 |
|---|---|---|
| `bg-primary` | `#1a2e1a` | 頁面背景主色（深森林綠） |
| `bg-surface` | `#243d24` | 卡片、表單背景 |
| `bg-border` | `#2f4a2f` | 邊框、分隔線 |
| `accent-gold` | `#d4a853` | CTA 按鈕、強調細節 |
| `accent-gold-light` | `#e8c97a` | hover 狀態、高亮 |
| `text-primary` | `#f5f0e8` | 主要文字（暖奶油白） |
| `text-secondary` | `#c9b99a` | 副標、說明文字（金棕） |

### 字體

- **Display / H1**：Playfair Display 700，英中混排
- **Heading / H2–H3**：Playfair Display 600
- **Body**：Inter 400
- **Button / Label**：Inter 500，letter-spacing: 0.05em

### 元件語言

- **按鈕（主要）**：金色實心背景 `#d4a853`，深綠文字，圓角 `4px`
- **按鈕（次要/ghost）**：透明底 + 金色邊框，hover 填滿金色
- **卡片**：`#243d24` 背景，`1px` 金色邊框 `#2f4a2f`，圓角 `8px`
- **輸入框**：深綠底 `#243d24`，奶油白文字，focus 時金色邊框
- **間距**：8px base grid（8/16/24/32/48/64px）

### Navbar

固定頂部，背景 `#1a2e1a`，下方 `1px` 金色細線。
Logo「花漾生活」用 Playfair Display，金色字。
導覽連結奶油白，hover 變金色。購物車 badge 金色底。

### Footer

深綠背景，品牌名 + 版權聲明，金色分隔線。

---

## 頁面規格

### 1. 首頁（index）

**結構（由上到下）：**
1. Navbar
2. Hero Banner — 橫排：左側大標題（Playfair Display）+ 副標 + 金色 CTA 按鈕；右側花卉攝影圖（圓角）
3. 精選推薦 — 章節標題 + 4 欄商品 grid（正方形圖 + 名稱 + 金色價格）
4. 品牌故事 — 左圖右文卡片，深綠背景
5. 全商品列表 — 3 欄 grid，每卡有圖、名稱、價格、加入購物車按鈕
6. 分頁控制 — 金色圓形頁碼
7. 顧客評價 — 3 欄白色評價卡（金色星星）
8. 服務特色 — 3 欄 icon + 標題 + 說明
9. Footer

### 2. 商品詳細頁（product-detail）

**結構：**
1. Navbar
2. 麵包屑導覽
3. 左半（md:1/2）：商品圖，佔滿圓角卡片
4. 右半（md:1/2）：
   - 商品名稱（Playfair Display H1）
   - 金色大價格
   - 庫存狀態（金色 badge）
   - 商品描述
   - 數量選擇器（深綠邊框）
   - 加入購物車 CTA（金色實心按鈕，全寬）
   - 購買須知（深綠卡片）
5. Footer

### 3. 購物車（cart）

**結構：**
1. Navbar
2. 頁標題
3. 免運進度條（金色漸層 bar）
4. 商品列表（深色卡片，每列：縮圖 / 名稱價格 / 數量控制 / 小計 / 刪除）
5. 訂單摘要卡片（小計 / 運費 / 總計 / 前往結帳按鈕）
6. Footer

### 4. 結帳（checkout）

**結構：**
1. Navbar
2. 頁標題
3. 左欄（lg:3/5）：收件資訊表單（深綠卡片，金色 focus 輸入框）
4. 右欄（lg:2/5，sticky）：訂單摘要（品項列表 / 小計 / 運費 / 總計 / 確認送出按鈕）
5. Footer

### 5. 登入 / 註冊（login）

**結構：**
1. Navbar
2. 頁面垂直置中卡片：
   - 品牌 logo「花漾生活」（Playfair Display）
   - Tab 切換（登入 / 註冊），選中 tab 金色底
   - 表單（Email、密碼 / 姓名、Email、密碼）
   - 提交按鈕（金色）
3. Footer

### 6. 我的訂單（orders）

**結構：**
1. Navbar
2. 頁標題
3. 訂單卡片列表（深色卡片，每張：訂單編號 / 日期 / 狀態 badge / 金額 / 查看詳情連結）
4. 空狀態（無訂單時顯示）
5. Footer

### 7. 訂單詳情（order-detail）

**結構：**
1. Navbar
2. 返回我的訂單連結 + 訂單編號標題
3. 訂單品項列表（表格樣式）
4. 收件資訊卡片
5. 費用摘要（小計 / 運費 / 總計）
6. Footer

### 8. 404 頁（404）

**結構：**
1. Navbar
2. 置中：大字「404」（Playfair Display，金色）/ 說明文字 / 回首頁 CTA
3. Footer

---

## 實作範圍

- 工具：Pencil MCP（繪製設計稿）+ ui-ux-pro-max（設計系統支援）
- 技術棧：維持現有 EJS + Tailwind CSS，新增 Google Fonts（Playfair Display、Inter）
- 不改動後端邏輯、API、資料庫

## 不在範圍內

- 後台（admin）頁面改版
- 新增功能（搜尋、篩選、wishlist）
- RWD 以外的平台（APP）
