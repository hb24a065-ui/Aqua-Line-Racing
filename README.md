# 🌊 Aqua Line Racing（アクアラインレーシング）
 
**日本語** | [English](#english)
 
### ▶ [今すぐ遊ぶ / Play now](https://hb24a065-ui.github.io/Aqua-Line-Racing/)
 
https://hb24a065-ui.github.io/Aqua-Line-Racing/
 
<!-- スクリーンショットを docs/screenshot.png に置いたら、下の行のコメントを外してください -->
<!-- ![Aqua Line Racing](docs/screenshot.png) -->
 
---
 
## 日本語
 
### 概要
 
**Aqua Line Racing** は、海洋生物が主役の 3D レースゲームです（PC・Web ブラウザ向け）。
シャチ、イルカ、アザラシ、カジキマグロ、マグロが、筒状の海中コースを 3 周して競います。
 
> **速さより、読みで勝つ。**
> バトルを握る鍵は「**海流**」と「**バブルリング**」。どちらも時間とともに変化します。
 
### 遊ぶ
 
- **ブラウザで遊ぶ（GitHub Pages）**：[https://hb24a065-ui.github.io/Aqua-Line-Racing/](https://hb24a065-ui.github.io/Aqua-Line-Racing/)
- **手元で遊ぶ**：`index.html` をブラウザで開くだけです（インストール不要）。
  3D ライブラリ（three.js）を CDN から読み込むため、**インターネット接続が必要**です。
 
**動作環境**：PC、キーボード操作、WebGL に対応した最新のブラウザ（Chrome / Edge / Firefox / Safari など）。
 
メニューの **「チュートリアル」** で、動かしながら操作・ブレーキ・ドリフト・リング・海流を順番に体験できます。
 
### 操作方法（初期設定）
 
| キー | 動作 |
|---|---|
| （自動） | アクセル |
| `W` / `S` | 上へ / 下へ |
| `A` / `D` | 左へ / 右へ |
| `Space` | ブレーキ |
| `A` / `D` ＋ `Space` | ドリフト |
| `Esc` / `P` | 一時停止 |
 
メニュー画面の「設定」で、キー割り当てと音量（マスター・効果音）を変更できます。
 
### ルール
 
海中のコースを **3 周** してゴールを目指します。レースでは順位を、タイムアタックではタイムを競います。
 
### スピードを上げる条件
 
1. **順流の海流**：緑の光の粒が流れるレーンの中に入ると、最大で約 25% 速くなります。
2. **バブルリング**：くぐるとブースト（最高速が約 35% アップ）。水色は約 1.6 秒、小さな**金色**は約 2.6 秒です。
3. **ドリフトブースト**：`A/D` ＋ `Space` でゲージを溜めて離すと、ブーストが発生します。
 
### スピードが落ちる条件
 
- **逆流の海流**（オレンジ）：約 25% 減速します。
- 壁（コースの端）にこすると減速します。
- ブレーキ、ほかのキャラとの接触でも減速します。
- カーブでは機体が外側へ流されます。ドリフトで流されにくくなります。
 
### 海流とバブルリング
 
- 海流のレーンは上下左右にゆらゆら動き、**順流（緑）と逆流（オレンジ）が時間で入れ替わります**。
- 画面左下のミニマップに海流が色で表示され、その上に「次の海流までの距離」と「あと○秒で変化」が出ます。
- バブルリングは位置が常に動きます。金色のリングは小さく難しい分、ブーストが強力です。
 
### ゲームモード
 
- **レース**：コースとキャラを選び、CPU を最大 3 体まで設定（キャラとレベル 1〜5）。自分を含めて最大 4 体で競います。
- **タイムアタック**：CPU なし。自己ベスト更新を目指します。
- **記録**：結果を自動保存し、モード・コース・キャラ・順位・タイムで並べ替えと絞り込みができます。
 
### キャラクター
 
| キャラ | タイプ | 最高速 / 加速 / 操作性 |
|---|---|---|
| シャチ | パワー型 | 64 / 1.0 / 0.85 |
| イルカ | バランス型 | 58 / 1.15 / 1.15 |
| アザラシ | テクニカル型 | 52 / 1.4 / 1.5 |
| カジキマグロ | 最高速型 | 70 / 0.8 / 0.7 |
| マグロ | スタミナ型 | 61 / 1.1 / 0.95 |
 
### コース
 
1. **コーラルサーキット**（★☆☆）：なだらかな周回コース
2. **ディープトレンチ**（★★☆）：起伏とカーブが多い深海
3. **ツイストリーフ**（★★★）：8 の字にねじれた難コース
 
### データについて
 
記録と設定は、お使いのブラウザ内（localStorage）にのみ保存されます。外部のサーバーへは送信されません。ブラウザのデータを消去すると、記録と設定も消えます。
 
### 使用技術
 
HTML / JavaScript と [three.js](https://threejs.org/)（r128、MIT License）。単一ファイル（`index.html`）で動作します。効果音はブラウザ上で合成しています（音声ファイルなし）。
 
### 制作について
 
- **企画**：hb24a065-ui
- 本作は、企画者の企画と指示に基づき、**生成 AI（Anthropic 社の Claude）を利用して作成**されています。
 
### ライセンス・利用規約
 
**All Rights Reserved（全権利留保）** です。詳細は [LICENSE](LICENSE) とゲーム内の「利用規約」を確認してください。
 
- ✅ プレイ、**配信・プレイ動画の投稿**は自由です。
- ❌ コードの取得・改ざん・二次利用・再配布・販売は禁止です。
- ❌ 政治的な利用、テロ行為などへの利用は禁止です。
- アイデア・企画・世界観の権利は企画者（hb24a065-ui）にあります。
 
---
 
## English
 
### Overview
 
**Aqua Line Racing** is a 3D racing game starring sea creatures (PC / web browser).
An orca, a dolphin, a seal, a marlin and a tuna race three laps through tube-shaped underwater courses.
 
> **Win by reading the sea, not just by being fast.**
> The keys to every battle are **ocean currents** and **bubble rings**. Both change over time.
 
### Play
 
- **Play in your browser (GitHub Pages):** [https://hb24a065-ui.github.io/Aqua-Line-Racing/](https://hb24a065-ui.github.io/Aqua-Line-Racing/)
- **Play locally:** just open `index.html` in a browser (no installation).
  The 3D library (three.js) is loaded from a CDN, so **an internet connection is required**.
 
**Requirements:** a PC with a keyboard and a recent WebGL-capable browser (Chrome / Edge / Firefox / Safari, etc.).
 
Try **"Tutorial"** in the menu to learn movement, braking, drifting, rings and currents by playing.
 
### Controls (default)
 
| Key | Action |
|---|---|
| (automatic) | Accelerate |
| `W` / `S` | Move up / down |
| `A` / `D` | Move left / right |
| `Space` | Brake |
| `A` / `D` + `Space` | Drift |
| `Esc` / `P` | Pause |
 
You can change the key bindings and the volume (master / sound effects) in **Settings** from the menu.
 
### Rules
 
Race **3 laps** through an underwater course. In Race mode you compete for position; in Time Attack you compete for your best time.
 
### How to go faster
 
1. **Favorable current:** entering a green lane of flowing light particles gives up to about +25% speed.
2. **Bubble rings:** passing through gives a boost (about +35% top speed). Normal rings last about 1.6 s; the small **gold** rings last about 2.6 s.
3. **Drift boost:** hold `A/D` + `Space` to fill the gauge, then release to get a boost.
 
### What slows you down
 
- **Adverse current** (orange): about 25% slower.
- Scraping the wall of the course.
- Braking, and contact with other racers.
- Curves push you toward the outside; drifting reduces this.
 
### Currents and bubble rings
 
- Current lanes sway up, down, left and right, and **switch between favorable (green) and adverse (orange) over time**.
- The minimap at the bottom left shows currents by color. Above it, you see the distance to the next current and "changes in X seconds".
- Bubble rings keep moving. Gold rings are smaller and harder to hit, but give a stronger boost.
 
### Game modes
 
- **Race:** choose a course and a character, then set up to 3 CPU opponents (character and level 1–5). Up to 4 racers including you.
- **Time Attack:** no CPU. Beat your personal best.
- **Records:** results are saved automatically and can be sorted and filtered by mode, course, character, rank and time.
 
### Characters
 
| Character | Type | Top speed / Accel / Handling |
|---|---|---|
| Orca | Power | 64 / 1.0 / 0.85 |
| Dolphin | Balanced | 58 / 1.15 / 1.15 |
| Seal | Technical | 52 / 1.4 / 1.5 |
| Marlin | Top speed | 70 / 0.8 / 0.7 |
| Tuna | Stamina | 61 / 1.1 / 0.95 |
 
### Courses
 
1. **Coral Circuit** (★☆☆): a gentle loop
2. **Deep Trench** (★★☆): deep-sea course with many hills and curves
3. **Twist Reef** (★★★): a twisted figure-eight, the hardest course
 
### About your data
 
Records and settings are stored only in your browser (localStorage). Nothing is sent to any server. Clearing your browser data also clears your records and settings.
 
### Tech
 
HTML / JavaScript and [three.js](https://threejs.org/) (r128, MIT License). Runs as a single file (`index.html`). Sound effects are synthesized in the browser (no audio files).
 
### Credits
 
- **Planner / Owner:** hb24a065-ui
- This game was **created with generative AI (Anthropic's Claude)**, based on the planner's concept and instructions.
 
### License and terms
 
**All Rights Reserved.** See [LICENSE](LICENSE) and the in-game "Terms of Use" (利用規約, in Japanese) for details.
 
- ✅ Playing, and **streaming / posting gameplay videos**, is free.
- ❌ Obtaining the code, modifying it, reusing it as a secondary work, redistributing or selling it is prohibited.
- ❌ Political use, and use for terrorism or similar acts, is prohibited.
- The rights to the ideas, concept and world belong to the planner (hb24a065-ui).
 
