# 🧟 殭屍圍城 Zombie Siege

3D 多人守屋遊戲：殭屍一波波衝嚟拆你間屋，你同朋友（唔夠人有 Bot 幫手）
守住據點、打殭屍賺錢、買勁武器、整返好道牆，睇下守到第幾波。

殭屍有三種：**阿殭**（普通）、**跑得快過巴士**（快）、**食咗十碗飯**（大隻坦克）。

## 點玩

- **⚡ 快速開始**：自動入一間未滿嘅公開房，冇房就幫你開新房。唔使房間 code，唔使等。
- **🏠 ALI 間房**：固定房，朋友入嚟主畫面撳呢個掣就一齊玩，唔同班都唔使傳 code。
- **公開房間列表**：主畫面會列出開緊嘅房（房名／人數／第幾波），撳「入房玩」即刻中途加入。
- **🤖 單人 + Bot**：離線都玩得，Bot 隊友幫你守。
- 人唔夠有 Bot 補位（隊伍目標 4 人），真人入嚟 Bot 就自動走。
- 死咗 3 秒就喺屋企重生，唔使坐喺度等成局完。
- 打死殭屍有錢：買散彈槍（$300）、機關槍（$700）、雷射炮（$1500），
  仲可以整牆（$100，據點 +90 血）同補血（$50）。
- 據點血量歸零就輸；每波之間有休息時間，可以撳「即刻下一波」拎獎金。

## 操作

| | 電腦 | 手機 |
|---|---|---|
| 行 | WASD（Shift 跑） | 左邊搖桿 |
| 望 | 撳一下畫面鎖定滑鼠 | 右邊拖動 |
| 開槍 | 按住左鍵 | 紅色「開槍」掣（可以邊行邊射） |
| 商店 | B 掣或者右上「商店」 | 右上「商店」 |

## 部署到 GitHub Pages

1. 去 GitHub 開一個新 repo，名例如 `zombie-siege`（Public）。
2. 將 `index.html` 上載到 repo 根目錄（呢個 README 可以一齊上載，唔影響遊戲）。
3. 去 repo 嘅 **Settings → Pages**，Source 揀 **Deploy from a branch**，
   Branch 揀 **main**、資料夾揀 **/ (root)**，撳 Save。
4. 等一兩分鐘，遊戲網址就會係：
   **https://realyoking.github.io/zombie-siege/**
5. 將條 link send 俾朋友就玩得；想放入 Google Sites 就用「嵌入 → 網址」貼呢條 link。

## 多人連線說明

- 用返現有 Firebase project（`night-school-d2a79`）嘅 Realtime Database，
  資料放喺新路徑 `zombieSiege/rooms`，唔會掂到《夜校》嘅資料。
- 房主（host）負責模擬殭屍／波次／據點血量，其他玩家同步位置同開槍命中；
  房主離開咗，最早入房嗰位玩家會自動接手，遊戲唔會停。
- 需要 Firebase 開咗 **Anonymous（匿名）登入**（Authentication → Sign-in method → Anonymous → Enable），
  同埋 Realtime Database 規則容許已登入用戶讀寫 `zombieSiege` 路徑，例如：

  ```json
  {
    "rules": {
      "zombieSiege": {
        ".read": "auth != null",
        ".write": "auth != null"
      }
    }
  }
  ```

  （加呢段嗰陣記得保留返你原本《夜校》嗰啲規則，唔好成份覆蓋。）
- 如果 Firebase 連唔到或者未開匿名登入，主畫面會出通知講明邊度出問題，
  同時「單人 + Bot」照樣玩得，唔會卡喺載入畫面。
- 外部載入只有兩個學校試過嘅 CDN：Three.js（cdnjs）同 Firebase（gstatic），
  冇 Google Fonts；如果 Three.js 俾網絡封咗，會自動轉 2D 俯視模式照玩，
  畫面會寫明邊個載入唔到。

## 檔案

- `index.html` — 成隻 game（單檔，約 60KB），唔使 build，唔使其他資產檔。
