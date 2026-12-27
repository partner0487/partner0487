## Hi, 我是 Partner 👋

目前在成功大學資訊工程研究所念碩士（預計 2028 年畢業），大學讀的是海洋大學資工。

平常最喜歡的事就是寫程式、把想法做成真的能用的東西。研究以外也常做一些自己用得到的小工具。

- 🎓 成大資訊所 碩士生（2028）
- 🔬 研究方向：電腦視覺、深度學習
- 💻 喜歡各種軟體開發
- 🌐 個人網站：[partner0487.github.io](https://partner0487.github.io)
- 📫 partner0487@gmail.com

### 常用工具

<img src="https://skillicons.dev/icons?i=python,pytorch,opencv,cpp,git" />

也寫過：

<img src="https://skillicons.dev/icons?i=c,cs,java,kotlin,dart,js,ts,react,nodejs,rust,php,unity,tensorflow&perline=13" height="36" />

### 作品

**實驗室研究/計畫**

- <img src="https://skillicons.dev/icons?i=python" width="18" /> **Hitter Skeleton**<br>
  棒球打擊動作分析：兩台工業相機從正面和側面同步錄影，YOLO 偵測打者和球棒、ViTPose 抓骨架，分析揮棒、動作階段和 3D 姿態。從學長姐那邊接手的計畫，我負責繼續開發和優化。
- <img src="https://skillicons.dev/icons?i=python" width="18" /> **NckuH Gait Skeleton**<br>
  人體骨架與步態分析：從側面拍行走影片，YOLO 偵測、BoTSORT 追蹤、ViTPose 抓 26 個關節點，算出關節角度和時空、姿勢等步態指標，並和 IMU 量到的關節角度比對驗證。附操作介面，可以一次批量分析所有受試者的影片。

**碩士課程**

- <img src="https://skillicons.dev/icons?i=python" width="18" /> [**Applying Reinforcement Learning to 2D Precision Platformer Games**](https://github.com/partner0487/RL_Platform_Game)<br>
  自己寫的 PyGame 平台跳躍遊戲，再訓練 agent 去玩。一個讀遊戲數值的 PPO、一個只看畫面的 CNN，比較兩者的表現。
- <img src="https://skillicons.dev/icons?i=python" width="18" /> [**文字提示的物件偵測與分割**](https://github.com/partner0487/Owl_Sam)<br>
  輸入一段文字（例如「螺帽、墊片」），NanoOWL 找出物件的框、NanoSAM 再切出遮罩，即時顯示各零件的數量和面積。兩個模型都用 TensorRT 跑在 Jetson Orin Nano 上。
- <img src="https://skillicons.dev/icons?i=python" width="18" /> [**產線多物件追蹤監控系統**](https://github.com/partner0487/ByteTrack_Improve)<br>
  多物件追蹤的產線監控系統。原版 ByteTrack 在高速輸送帶上，相鄰兩幀的框幾乎不重疊，172 顆胡椒粒只數到 1 顆；加上輸送帶速度先驗和中心距離匹配後，原速到 6 倍速的計數誤差都在 1.2% 以內。偵測器可以用自己訓練的 YOLO11，也能換成只給文字提示的 OWLv2，附 Gradio 監控介面。

**個人專案**

- <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/partner0487/hoyoCalendar/main/assets/logo_black_removebg.png"><img src="https://raw.githubusercontent.com/partner0487/hoyoCalendar/main/assets/logo_white_removebg.png" width="18" /></picture> [**二遊更新日曆**](https://github.com/partner0487/hoyoCalendar)（[Demo](https://hoyo-calendar.vercel.app)）<br>
  自動抓原神、星鐵、鳴潮、異環、絕區零的官網公告，整理成日曆看板，不用登入就能訂閱到 Google、Apple 或 Outlook 日曆。
- <img src="https://raw.githubusercontent.com/partner0487/hoyoTTS/main/assets/icon.png" width="18" /> [**hoyoTTS**](https://github.com/partner0487/hoyoTTS)<br>
  擷取原神的遊戲畫面，用 OCR 辨識劇情對話的角色和台詞，再用本機的 GPT-SoVITS 角色語音模型念出來。
- <img src="https://raw.githubusercontent.com/partner0487/TaskSystem/main/docs/icon.png" width="18" /> [**任務系統**](https://github.com/partner0487/TaskSystem)<br>
  Android 待辦 App：主線、支線、每週、每日四種任務，沒做完的任務會一直掛在通知欄，拉下來就能完成或放棄。
- <img src="https://raw.githubusercontent.com/partner0487/Auto_Doctor_Checker/main/assets/icon.png" width="18" /> [**全國雲端候診中心 自動提醒**](https://github.com/partner0487/Auto_Doctor_Checker)<br>
  盯著全國雲端候診中心的叫號進度，依最近的叫號速度估算還要多久，快輪到自己時響鈴、跳通知提醒。
- <img src="https://raw.githubusercontent.com/partner0487/Auto_WuwaTappo/main/assets/icon.png" width="18" /> [**Auto Wuwa Tappo**](https://github.com/partner0487/Auto_WuwaTappo)<br>
  自動領鳴潮桌寵 Wuwa Tappo 的寶箱：讀桌寵泡泡上的倒數，時間到就用背景點擊領取，不會動到滑鼠，玩全螢幕遊戲時也照樣領。
- <img src="https://raw.githubusercontent.com/partner0487/Jiaobei_AR/main/Assets/Jiaobei/Icon/AppIcon.png" width="18" /> [**AR 擲筊**](https://github.com/partner0487/Jiaobei_AR)（[下載](https://github.com/partner0487/Jiaobei_AR/releases)）<br>
  用手機鏡頭在真實的地面上擲筊：雙手捧筊、伸手、鬆手，筊杯靠真實物理落地，判斷聖筊、笑筊或陰筊。
- <img src="https://raw.githubusercontent.com/partner0487/BeyondWatch/main/assets-src/icon/icon.png" width="18" /> [**BeyondWatch**](https://github.com/partner0487/BeyondWatch)（[網站](https://beyond-watch.vercel.app) · [下載](https://github.com/partner0487/BeyondWatch/releases/latest)）<br>
  鬥陣特攻 2 的輔助網站和 Windows 桌面版：看官方英雄數據、依照敵我陣容和地圖推薦英雄、推薦競技要禁用的英雄，數據每天自動更新。桌面版在遊戲中按 Tab 就會辨識計分面板，把雙方陣容和地圖自動填進推薦頁。
- <img src="https://raw.githubusercontent.com/partner0487/LOL_KillFeed_Maker/main/public/favicon.svg" width="18" /> [**LOL KillFeed Maker**](https://github.com/partner0487/LOL_KillFeed_Maker)（[網站](https://lolkillfeedmaker.vercel.app)）<br>
  英雄聯盟的擊殺通知和擊殺公告產生器：選擊殺者、助攻和被擊殺的英雄，排好順序後播放動畫，匯出透明 PNG、WebM、MP4 或 GIF，拿去剪片、做縮圖或疊在直播上。外觀、圖示、音效和台服播報員的語音都用遊戲裡的原檔，全部在瀏覽器裡完成，不用安裝。

**大學課程**

- <img src="https://raw.githubusercontent.com/partner0487/partner0487.github.io/main/images/projects/2d-to-3d.png" width="18" /> **突破次元：2D 圖片變成 3D 模型**<br>
  大學畢業專題：上傳一張正面人像照片，或用 Webcam 拍一張，就能轉成 3D 模型；也可以先一鍵卡通化，做成卡通版的 3D 公仔。TripoSR 負責重建模型，YOLACT 把人物切出來當正面材質，再由 Blender 腳本貼回模型補上顏色。
- <img src="images/ntou-auction.png" width="18" /> **海大拍賣平台 NTOU Auction**（[前端](https://github.com/partner0487/ntou-auction-react) / [後端](https://github.com/partner0487/ntou-auction-java)）<br>
  給海大師生用的二手交易平台，有直購和競標兩種模式。
- <img src="https://raw.githubusercontent.com/partner0487/NTOU-credit-calculation/master/image/logo.png" width="18" /> [**海大資工 學分計算機**](https://github.com/partner0487/NTOU-credit-calculation)<br>
  海大資工學分計算機 Android App：輸入姓名學號、勾選已修完的課程，就能計算學分，支援匯入匯出。
- <img src="https://skillicons.dev/icons?i=html" width="18" /> [**崩鐵圖鑑**](https://github.com/partner0487/honkai_wiki)<br>
  星穹鐵道角色資料查詢網站。
- <img src="https://skillicons.dev/icons?i=html" width="18" /> [**Overwatch2 最佳陣容模擬器**](https://github.com/DHugo324/Web-Programming-Project)<br>
  依照敵方陣容推薦我方適合的英雄組合，另外附英雄和角色類型介紹。
- <img src="https://skillicons.dev/icons?i=java" width="18" /> [**圖片魔法師**](https://github.com/partner0487/JAVA_EndTerm_project)<br>
  Java 圖片編輯器，可以套濾鏡、合成圖片、編輯 GIF。

### GitHub 統計

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=partner0487&theme=radical" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=partner0487&theme=radical" />
</div>
