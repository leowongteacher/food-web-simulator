<p align="center"><b>🌐 <a href="#-中文版">中文</a> | <a href="#-english-version">English</a></b></p>

---

<a id="-中文版"></a>
# 🌾 草原生態管理員 Food Web Simulator

一個互動式食物網學習遊戲,供中學生探索食物網、能量流動、分解者及生態平衡。單一 HTML 檔案,不需安裝,用瀏覽器即可遊玩。

## 🔗 立即遊玩

👉 **[https://leowongteacher.github.io/food-web-simulator/food_web_simulator_v5.html](https://leowongteacher.github.io/food-web-simulator/food_web_simulator_v5.html)**

支援電腦、平板及手機瀏覽器。

## 🎯 學習目標

- 能畫出食物網,並以箭頭表示**能量流向**(被吃者 → 食者)
- 理解生產者、消費者、分解者的角色
- 分辨食物鏈與食物網,明白為何網越複雜,生態系統越穩定
- 預測某物種消失或暴增後,對整個生態系統的連鎖影響
- 以數據和模擬結果,解釋並設計方法恢復生態平衡

## 🐇 遊戲內容

遊戲包含 7 種生物:草(生產者)、兔、蝗蟲、蛙、狼、鷹,以及真菌(分解者)。

| 關卡 | 內容 |
|------|------|
| ① 建網 | 拖拉箭頭建立 6 條食物關係,並連接分解者。答錯會得到由淺入深的提示(一般提示 → 謎語線索 → 直接提示) |
| ② 任務 1:狼消失了 | 兔子暴增,3 步內穩定草原 |
| ③ 任務 2:農藥事件 | 青蛙死亡、蝗蟲暴增,3 步內修復 |
| ④ 任務 3:乾旱 | 草生長大減,4 步內讓所有生物度過 30 天 |
| ⑤ 沙盒 + 測驗 | 自由做實驗,並回答問題 |
| ⑥ 證書 | 根據總分(滿分 100)頒發金、銀、銅獎證書 |

關卡可按任意次序挑戰。

## ✨ 特色

- **拖拉式建網**:即時判斷對錯,並分「基本概念」(−1)與「致命錯誤」(−2)兩級扣分
- **30 天生態模擬**:以數學模型計算各物種數量變化,並以動畫箭頭顯示能量流動
- **科學解釋**:每一步操作都會評估成效(有效 / 無效 / 有害),並說明原因
- **貓頭鷹博士提示系統**:循序漸進,鼓勵學生思考而非直接給答案
- **證書下載**:可下載 PNG 或列印
- **本機排行榜**:成績只存於瀏覽器,不收集個人資料
- 全程繁體中文介面,動畫風格適合初中學生

## 🧑‍🏫 教學建議

1. **課前**:複習生產者、消費者、分解者及能量流動。
2. **課堂**:學生先完成「建網」,再選擇一個任務。
3. **課後**:在沙盒自由實驗,並回答測驗題。
4. **討論**:為何同一個任務,不同學生的做法得分不同?
5. 學生可把證書或成績碼交給老師集中記錄。

## 💻 本機使用

```bash
git clone https://github.com/leowongteacher/food-web-simulator.git
cd food-web-simulator
```

直接用瀏覽器開啟 `food_web_simulator_v5.html` 即可,不需要伺服器或額外套件。

## 🛠 技術

- 純 HTML + CSS + JavaScript(單一檔案)
- SVG 繪製生物與食物網,Canvas 繪製數量曲線及證書
- 確定性模擬模型(結果可重現)
- 使用 `localStorage` 儲存排行榜

## 🏫 製作

浸信會呂明才中學 科學科

## 📄 授權

© 浸信會呂明才中學 科學科。本作品供教育用途使用。如需轉載或修改,請先與作者聯絡。

<p align="right"><a href="#top">⬆ 回到頂部</a></p>

---

<a id="-english-version"></a>
# 🌾 Grassland Ecosystem Manager – Food Web Simulator

An interactive learning game for secondary students to explore food webs, energy flow, decomposers and ecological balance. It is a single HTML file: no installation needed, just open it in a browser.

## 🔗 Play Now

👉 **[https://leowongteacher.github.io/food-web-simulator/food_web_simulator_v5.html](https://leowongteacher.github.io/food-web-simulator/food_web_simulator_v5.html)**

Works on desktop, tablet and mobile browsers. The interface is in Traditional Chinese.

## 🎯 Learning Objectives

- Build a food web with arrows showing the **direction of energy flow** (eaten → eater)
- Understand the roles of producers, consumers and decomposers
- Distinguish a food chain from a food web, and explain why a more complex web is more stable
- Predict the knock-on effects when a species disappears or its population booms
- Use simulation results to explain and design ways to restore ecological balance

## 🐇 Game Content

The game features seven organisms: grass (producer), rabbit, locust, frog, wolf, eagle, and fungi (decomposer).

| Stage | Description |
|-------|-------------|
| 1. Build the Web | Drag arrows to build 6 feeding relationships and link a decomposer. Wrong answers trigger progressive hints (general tip → riddle clue → direct hint). |
| 2. Mission 1: The Wolves Vanish | Rabbits explode in number. Stabilise the grassland within 3 steps. |
| 3. Mission 2: Pesticide Incident | Frogs die and locusts boom. Restore balance within 3 steps. |
| 4. Mission 3: Drought | Grass growth collapses. Keep all species alive for 30 days within 4 steps. |
| 5. Sandbox + Quiz | Run free experiments and answer questions. |
| 6. Certificate | Earn a gold, silver or bronze certificate based on your total score (out of 100). |

Stages can be played in any order.

## ✨ Features

- **Drag-and-drop web building** with instant feedback and two penalty levels: basic concept errors (−1) and critical errors (−2)
- **30-day ecosystem simulation** based on a mathematical model, with animated arrows showing energy flow
- **Scientific explanations**: every action is rated as effective, ineffective or harmful, with reasons
- **Dr. Owl hint system**: graded hints that encourage thinking rather than giving answers away
- **Downloadable certificate** (PNG) or print option
- **Local leaderboard**: scores are stored only in the browser; no personal data is collected
- Colourful animated design suited to junior secondary students

## 🧑‍🏫 Suggested Classroom Use

1. **Before class**: review producers, consumers, decomposers and energy flow.
2. **In class**: students complete "Build the Web", then choose a mission.
3. **After class**: experiment in the sandbox and answer the quiz.
4. **Discussion**: why do different students score differently on the same mission?
5. Students can submit their certificate or score code to the teacher for records.

## 💻 Run Locally

```bash
git clone https://github.com/leowongteacher/food-web-simulator.git
cd food-web-simulator
```

Open `food_web_simulator_v5.html` in any browser. No server or dependencies are required.

## 🛠 Tech

- Pure HTML, CSS and JavaScript (single file)
- SVG for organisms and the food web; Canvas for population graphs and certificates
- Deterministic simulation model (reproducible results)
- `localStorage` for the leaderboard

## 🏫 Credits

Science Department, Baptist Lui Ming Choi Secondary School

## 📄 License

© Science Department, Baptist Lui Ming Choi Secondary School. For educational use. Please contact the author before redistributing or modifying.

<p align="right"><a href="#top">⬆ Back to top</a></p>
