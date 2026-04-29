# Minesweeper Leaderboard｜踩地雷積分與排行榜系統

這是一個以 **Java Swing 桌面應用程式** 實作的踩地雷遊戲作品。專案不只完成基本遊戲流程，也整合了 **會員登入、每日簽到、積分升等、闖關紀錄、排行榜與 Excel 匯出** 等延伸功能，讓傳統單機小遊戲具備可持續遊玩的帳號成長機制與資料統計能力。

本作品主要展示我在 **Java GUI、事件驅動設計、MVC / DAO 分層、JDBC 資料庫操作、MySQL 資料表設計與 Apache POI 報表輸出** 方面的實作能力。

---

## 專案定位

踩地雷本身是典型的邏輯型遊戲，但本專案將其擴充為一套具備「遊戲化會員系統」的小型桌面應用：

- 玩家可以註冊、登入並保留個人遊戲資料。
- 每日首次登入可觸發簽到並累積積分。
- 勝利後依關卡難度給予不同積分，並依總積分自動升等。
- 每次通關紀錄會寫入 MySQL，作為排行榜與個人紀錄來源。
- 排行榜支援 Top 排名與「自己是否上榜」的補充顯示。
- 可將個人或全體玩家的闖關紀錄匯出為 Excel 報表。

因此，本作品不只是單一遊戲畫面，而是包含 **登入驗證、資料持久化、分層架構、排行榜計算、報表輸出與 GUI 互動流程** 的完整 Java 桌面系統。

---

## 介面截圖

以下截圖用於補充系統實際操作情境，README 仍以架構與功能說明為主，因此圖片尺寸刻意控制在中小尺寸，避免影響閱讀重點。

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>遊戲結果畫面</strong><br>
      <sub>踩中地雷後顯示 Game Over，呈現地雷計數、遊戲時間與關卡格子狀態。</sub><br><br>
      <img src="./docs/images/minesweeper-game-over.png" width="260" alt="踩地雷 Game Over 畫面">
    </td>
    <td width="50%" valign="top">
      <strong>每日簽到機制</strong><br>
      <sub>玩家每日首次登入可簽到並獲得積分，同時顯示本週簽到進度。</sub><br><br>
      <img src="./docs/images/daily-checkin.png" width="300" alt="每日簽到畫面">
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>個人資訊與闖關紀錄</strong><br>
      <sub>整合玩家等級、積分、簽到狀態與 Easy / Advanced / Hard 三種關卡紀錄。</sub><br><br>
      <img src="./docs/images/profile-record.png" width="330" alt="個人資訊與闖關紀錄畫面">
    </td>
    <td width="50%" valign="top">
      <strong>Excel 報表匯出</strong><br>
      <sub>使用 Apache POI 匯出關卡排行資料，並依關卡產生不同工作表。</sub><br><br>
      <img src="./docs/images/excel-export.png" width="330" alt="Excel 匯出報表畫面">
    </td>
  </tr>
</table>

---
## 技術亮點

| 類別 | 說明 |
|---|---|
| Java Swing GUI | 使用 Swing 製作登入、註冊、主選單、關卡、規則、個人資料、排行榜等多個視窗 |
| MVC / DAO 分層 | 將 UI、商業邏輯、資料存取與資料模型拆分，降低程式耦合度 |
| MySQL / JDBC | 使用 JDBC 連接 MySQL，儲存玩家資料、積分、簽到紀錄與遊戲結果 |
| Maven 專案管理 | 使用 Maven 管理 MySQL Connector 與 Apache POI 依賴 |
| 遊戲邏輯封裝 | 將地雷配置、周圍地雷計算、空白格展開、勝負判斷等邏輯集中於工具類別 |
| 積分與等級制度 | 依簽到與遊戲勝利累積分數，並透過等級表自動計算玩家等級 |
| 排行榜機制 | 支援全玩家等級排行、各關卡通關時間排行、Top 排名與本人排名補充顯示 |
| Excel 匯出 | 使用 Apache POI 匯出個人與全體玩家三關卡紀錄，並自動調整欄寬提升可讀性 |
| UI 一致性 | 使用 UITheme、TableModel、Renderer 等工具統一畫面風格與表格顯示邏輯 |

---

## 使用技術

- **Language**：Java 8
- **GUI**：Java Swing / WindowBuilder
- **Build Tool**：Maven
- **Database**：MySQL
- **Database Access**：JDBC
- **Report Export**：Apache POI
- **IDE**：Eclipse

---

## 核心功能

### 1. 會員系統

- 玩家註冊新帳號。
- 登入後進入遊戲主選單。
- 支援 Guest 模式與正式會員模式。
- 正式會員的分數、等級、簽到狀態與遊戲紀錄會保存至 MySQL。

### 2. 每日簽到與積分成長

- 每日首次登入可進行簽到。
- 同一天不重複簽到，避免重複加分。
- 以週為單位累計簽到進度，跨週後自動重置。
- 簽到可增加分數，並觸發等級重新計算。

### 3. 三種踩地雷關卡

系統提供三種不同難度：

| 關卡 | 說明 | 勝利積分 |
|---|---|---:|
| Easy | 基礎難度，適合快速遊玩 | +5 |
| Advanced | 中階難度，地圖與地雷數提升 | +30 |
| Hard | 高階難度，挑戰性最高 | +100 |

遊戲邏輯包含：

- 隨機地雷配置
- 周圍地雷數計算
- 點擊空白格後自動展開鄰近區域
- 插旗狀態管理
- 勝利判斷
- 失敗時顯示所有地雷
- 勝利 / 失敗音效與圖示資源

### 4. 玩家積分與等級制度

玩家分數來源包含：

- 每日簽到分數
- Easy 通關分數
- Advanced 通關分數
- Hard 通關分數

系統使用等級表計算玩家等級，最高可達 Lv.10。此設計讓遊戲具備持續累積與成長感，也讓排行榜不只比較單場成績，也能呈現玩家長期累積成果。

### 5. 排行榜與個人紀錄

排行榜分為兩大類：

#### 玩家等級排行

- 依玩家等級與分數排序。
- 顯示 Top 玩家。
- 若目前登入玩家未進入 Top 排名，仍會額外顯示自己的排名，避免使用者找不到自身位置。

#### 各關卡通關時間排行

- 依 Easy / Advanced / Hard 分別統計。
- 以通關時間作為排序依據。
- 支援 Top 排名與個人排名補充顯示。
- 同時間成績會保留相同排名邏輯。

### 6. Excel 報表匯出

系統提供 Excel 匯出能力，適合展示 Java 桌面系統與商業報表處理能力。

可匯出內容包含：

- 個人三關卡通關紀錄
- 全玩家三關卡排行榜
- Easy / Advanced / Hard 分頁資料
- 名次、使用者、花費時間、完成時間
- 欄寬自動調整，避免資料被截斷

---

## 資料庫設計

本專案使用 MySQL 作為主要資料儲存來源，資料庫名稱為：

```sql
minesweeper
```

主要資料表如下：

### user

用於保存玩家帳號、密碼、等級、分數與簽到資訊。

| 欄位 | 說明 |
|---|---|
| id | 玩家流水號 |
| username | 玩家帳號 |
| password | 玩家密碼 |
| level | 玩家等級 |
| score | 玩家累積分數 |
| latest_checkin | 最近一次簽到日期 |
| checkin_week | 簽到週期 |
| checkin_count | 當週簽到次數 |

### result

用於保存玩家每次通關紀錄。

| 欄位 | 說明 |
|---|---|
| id | 紀錄流水號 |
| username | 玩家帳號 |
| time_spend | 通關耗時 |
| time_now | 通關完成時間 |
| map_level | 關卡等級，1 = Easy，2 = Advanced，3 = Hard |

---

## 專案架構

```text
MinesweeperLeaderboard/
├─ pom.xml
├─ src/main/java/
│  ├─ controller/
│  │  ├─ LoginUI.java              # 登入畫面
│  │  ├─ SignUI.java               # 註冊畫面
│  │  ├─ CheckinUI.java            # 每日簽到畫面
│  │  ├─ GameTopUI.java            # 遊戲主選單
│  │  ├─ ProfileUI.java            # 玩家個人資料
│  │  ├─ RuleUI.java               # 遊戲規則說明
│  │  ├─ gameLevel/
│  │  │  ├─ EasyGameUI.java        # Easy 關卡
│  │  │  ├─ AdvancedUI.java        # Advanced 關卡
│  │  │  └─ HardGameUI.java        # Hard 關卡
│  │  └─ rank/
│  │     ├─ ResultRankUI.java      # 通關時間排行榜
│  │     └─ UserRankUI.java        # 玩家等級排行榜
│  ├─ dao/
│  │  ├─ UserDaoImpl.java          # 玩家資料存取
│  │  └─ ResultDaoImpl.java        # 遊戲結果資料存取
│  ├─ service/
│  │  ├─ UserServiceImpl.java      # 玩家註冊、簽到、加分、升等邏輯
│  │  └─ ResultServiceImpl.java    # 通關紀錄查詢與新增
│  ├─ model/
│  │  ├─ User.java                 # 玩家模型
│  │  ├─ Result.java               # 通關結果模型
│  │  ├─ Rank.java                 # 排名包裝模型
│  │  └─ BombMap.java              # 地圖格子模型
│  └─ util/
│     ├─ Tool.java                 # DB 連線、日期、共用工具
│     ├─ LevelTable.java           # 等級門檻表
│     ├─ UserWeekTool.java         # 週期判斷工具
│     ├─ gameSettings/
│     │  ├─ BombMapTool.java       # 地雷配置與周圍地雷計算
│     │  ├─ GameControl.java       # 勝負判斷與空白格展開
│     │  ├─ BombResources.java     # 圖示資源載入
│     │  ├─ BombButton.java        # 地雷按鈕元件
│     │  └─ Ranking.java           # 排名計算與 Excel 匯出
│     ├─ tableModel/
│     │  ├─ ResultRankTableModel.java
│     │  └─ UserRankTableModel.java
│     └─ ui/
│        ├─ UITheme.java           # 統一 UI 風格
│        └─ HighlightRowRenderer.java
└─ src/main/resources/
   ├─ icons/                       # 地雷、數字、勝負圖示
   ├─ sounds/                      # 勝利 / 失敗音效
   └─ fonts/                       # 數位字型資源
```

---

## 系統流程

```text
啟動 LoginUI
   ↓
登入 / 註冊 / Guest 模式
   ↓
每日簽到檢查
   ↓
進入遊戲主選單 GameTopUI
   ↓
選擇 Easy / Advanced / Hard
   ↓
進行踩地雷遊戲
   ↓
勝利後寫入 result 紀錄並增加積分
   ↓
重新計算玩家等級
   ↓
查看排行榜或匯出 Excel 報表
```

---

## 安裝與執行

### 1. 匯入資料庫

請先於 MySQL 匯入專案提供的 SQL：

```bash
mysql -u root -p < minesweeper.sql
```

SQL 會建立 `minesweeper` database，並建立 `user` 與 `result` 資料表。

### 2. 確認 DB 連線設定

DB 連線設定位於：

```text
src/main/java/util/Tool.java
```

預設設定如下：

```java
String sql = "jdbc:mysql://localhost:3306/minesweeper";
String user = "root";
String password = "1234";
```

如本機 MySQL 帳號或密碼不同，請依環境調整。

### 3. 使用 Eclipse 執行

建議使用 Eclipse 匯入 Maven Project：

```text
File → Import → Existing Maven Projects → 選擇 MinesweeperLeaderboard
```

執行入口：

```text
controller.LoginUI
```

---

## Maven 依賴

本專案主要使用以下依賴：

| 套件 | 用途 |
|---|---|
| mysql-connector-java 8.0.33 | JDBC 連接 MySQL |
| Apache POI 5.5.1 | 匯出 Excel 報表 |

---

## 作品集展示重點

此作品適合用來展示以下能力：

1. **Java GUI 開發能力**  
   能使用 Swing 製作多視窗桌面應用，處理按鈕事件、表格顯示、畫面跳轉與資源載入。

2. **資料庫整合能力**  
   能透過 JDBC 操作 MySQL，完成帳號、積分、簽到與遊戲結果的資料持久化。

3. **分層架構設計能力**  
   將 Controller、Service、DAO、Model、Util 拆分，讓 UI 不直接處理 SQL，提升可讀性與維護性。

4. **商業邏輯封裝能力**  
   將每日簽到、週期重置、遊戲加分、等級計算、排行榜排序等規則集中於 Service 與工具類別。

5. **報表處理能力**  
   使用 Apache POI 將資料輸出為 Excel，展示桌面系統常見的資料匯出需求。

6. **使用者體驗設計意識**  
   排行榜不只顯示 Top 玩家，也補充顯示目前登入者的排名；Excel 欄寬會自動調整，提升資料可讀性。

---

## 後續優化方向

若要將此作品進一步工程化，可優先調整以下方向：

- 將 DAO 介面拆成獨立 public interface 檔案，強化抽象與測試彈性。
- 使用 try-with-resources 管理 Connection、PreparedStatement、ResultSet。
- 將 DB 連線資訊移至 properties 設定檔，避免寫死在程式中。
- 密碼改用雜湊儲存，提升帳號安全性。
- 將三個關卡 UI 的重複程式抽象成共用父類別或共用元件。
- 增加 JUnit 測試，驗證等級計算、排行榜排序與簽到邏輯。
- 將排行榜查詢改為 SQL 排序與分頁，提升資料量增加後的效能。

---

## 專案總結

本作品從傳統踩地雷遊戲出發，進一步整合會員、簽到、積分、升等、排行榜與 Excel 匯出，讓遊戲系統具備完整的資料流與操作流程。對作品集而言，本專案能清楚呈現我在 **Java 桌面應用、MVC / DAO 分層、MySQL / JDBC 整合、遊戲邏輯設計與報表輸出** 的實作能力。
