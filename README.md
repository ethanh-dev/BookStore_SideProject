# BookStore 網路書店

前後端分離的網路書店 Side Project。訪客可以瀏覽、搜尋書籍並加入購物車，會員可以管理個人資料，管理員則有獨立後台負責書籍上下架、用戶管理與銷售統計。

**前端** Vue 2・Vuex・Vue Router・Element UI・ECharts・Swiper　
**後端** Java 17・Spring Boot 3・Spring Data JPA・JWT　
**資料庫** SQL Server

![首頁：輪播圖、熱門書籍與新上架書籍](docs/screenshots/home.png)

> 截圖中的書籍、用戶與銷售數字皆為示範資料。

## 功能與畫面

### 商店

- 首頁顯示熱門書籍與新上架書籍前 10 名
- 以書名、作者、出版商或 ISBN 搜尋，可依分類、熱銷／新上架 Top 100 篩選，往下捲動自動載入更多
- 書籍詳細頁，並推薦同分類的熱銷書籍

![搜尋與分類篩選](docs/screenshots/search.png)

![書籍詳細頁](docs/screenshots/detail.png)

- 購物車不需登入就能使用：訪客的購物車存在瀏覽器，登入後自動合併到帳號
- 加入數量不會超過庫存

![購物車](docs/screenshots/cart.png)

- 支援手機版面

<img src="docs/screenshots/mobile.png" alt="手機版首頁與搜尋頁" width="560">

### 會員

- 註冊後寄送驗證信，點擊連結才開通帳號
- 可用帳號或電子郵件登入
- 忘記密碼：以信箱收到的 6 位數驗證碼重設，30 分鐘內有效
- 修改名稱、密碼與頭像

### 管理後台（`/admin`）

- **數據表**：今日／本週的上架與出售數、每月銷售數量與銷售額、銷售類別分佈

![後台數據表](docs/screenshots/admin-dashboard.png)

- **書籍管理**：新增、編輯、條件搜尋；下架採軟刪除，可以重新上架

![後台書籍管理](docs/screenshots/admin-books.png)

- **ISBN 自動帶入**：輸入 ISBN 後先查資料庫，查無資料再由 Google Books API 帶入書籍資訊

![編輯書籍](docs/screenshots/admin-book-edit.png)

- **用戶管理**：查詢與編輯用戶

## 本機啟動

需要 JDK 17、Node.js、SQL Server，以及一個可寄信的 Gmail 帳號（使用應用程式密碼）。

1. **建立資料庫**：在 SQL Server 建立名為 `bookStore` 的資料庫。資料表會在後端第一次啟動時自動建立。

   ```sql
   CREATE DATABASE bookStore;
   ```

2. **設定後端**：複製 `BookStore_Backend/src/main/resources/application-local.properties.example`
   為同目錄下的 `application-local.properties`，填入資料庫密碼、`JWT_SECRET`（至少 32 字元）與郵件帳密。
   這個檔案已被 `.gitignore` 忽略，機敏資訊不要寫進版本控制。

3. **安裝前端套件**

   ```
   cd BookStore_Frontend
   npm install
   ```

   選填：複製 `BookStore_Frontend/.env.example` 為 `.env.local`，填入 Google Books API 金鑰，供後台用 ISBN 帶入書籍資訊。
   金鑰會打包進前端，請在 Google Cloud 限制可使用的網址與 API。

4. **啟動**：在 Windows 執行根目錄的 `start_project.bat`，會同時啟動前後端。也可以開兩個終端機分別啟動：

   ```
   cd BookStore_Backend
   mvnw.cmd spring-boot:run -Dspring-boot.run.profiles=local
   ```

   ```
   cd BookStore_Frontend
   npm run serve
   ```

5. 開啟 <http://localhost:8080>（後端在 `http://localhost:8081/api`）。

新註冊的帳號都是一般會員。要進入後台，先註冊一個帳號，再到資料庫改成管理員：

```sql
UPDATE users SET role = 'ADMIN' WHERE account = '你的帳號';
```

後端也可以不用 local 檔案，改用環境變數：`DB_PASSWORD`、`JWT_SECRET`、`MAIL_USERNAME`、`MAIL_PASSWORD`
（完整清單見 `application.properties`）。

## 測試

```
cd BookStore_Backend
mvnw.cmd test        # 後端單元／Web 層測試，不需要資料庫
```

```
cd BookStore_Frontend
npm run lint         # 前端程式碼檢查
```

## 專案結構

```
BookStore_Backend/     Spring Boot API
  └─ src/main/java/yixian/website/
       ├─ controller/  API 入口（admin/ 為後台專用）
       ├─ service/     商業邏輯
       ├─ repository/  資料存取
       ├─ entity/      資料表對應
       ├─ dto/         請求與回應格式
       └─ security/    JWT 驗證與權限攔截
BookStore_Frontend/    Vue 前端（細節見該目錄的 README）
start_project.bat      一次啟動前後端
```

## API 約定

- 路徑都在 `/api` 底下，回應格式統一為 `{code, data, message}`，`code` 與 HTTP status 一致。
- 需要登入的 API 以 `token` 標頭帶 JWT；`/api/admin/**` 只有管理員（role = `ADMIN`）可以使用。

## 暫未完成的功能

- 結帳頁已有收件資訊表單與訂單摘要，送出訂單尚未串接後端
- 會員的購買紀錄頁
