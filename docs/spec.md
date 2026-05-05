# 振りコード（huriko-do）仕様書

> 本仕様書は `index.html` の現状実装を唯一の正として逆生成したもの。
> 共通の型は `docs/types.md`、命名・規約は `docs/conventions.md` を参照する。

## 1. アプリ概要
- 名称: 振りコード
- 目的: N 本の異なる周期の振り子振動を見せながら QR コードを「組み上げる」視覚演出ツール
- 完成 QR は `https://ja.wikipedia.org/wiki/Special:Random` を指す
- 完全静的シングル HTML（`index.html` 一枚）

## 2. 用語
| 用語 | 意味 |
| --- | --- |
| 振り子（pendulum） | 単振り子1本。物理パラメータと充填予定セルを持つ |
| ヒット（hit） | 振り子が周期境界に達して下端のボタンを叩く事象 |
| ボタン | 各振り子の最下点付近に置かれた白枠の四角 |
| セル | QR コードの 1 モジュール（1px 単位） |
| 現像（develop） | 全セル充填後、グレー → 白へ補間する完成演出 |
| 参照座標系 | 描画基準の論理座標系（160 × 320） |

## 3. 画面構成
- 黒一色の全画面ステージ（body 背景・canvas 背景ともに `#000`）
- canvas は viewport 全面（width/height = 100%）
- 1:2 の参照フレーム（160 × 320）を viewport の中央に配置
  - フレーム幅 `frameW = min(viewW, viewH / 2)`、高さ `frameH = frameW * 2`
  - 余白は黒背景にそのまま溶ける
- 画面下部にツールボックス（スライダー＋3ボタン）

## 4. UI コンポーネント

### 4.1 ツールボックス（`#toolbox`）
- `position: fixed` で画面下に固定
- 配置: 中央寄せ、要素間 gap = 18px
- 縦位置: `bottom = max(8, viewH - midY - tbHeight/2)`
  - `qrBottomY = frameY + (qrTop + qrSide) * scale`
  - `midY = (qrBottomY + viewH) / 2`
  - QR 下端と viewport 下端の中間にツールボックス中心が来るよう計算
  - safe-area-inset-bottom を padding に加算

### 4.2 N スライダー（`#n-slider`）
- `<input type="range">`、`min=1, max=30, step=1, value=21`
- 表示幅 110px、トラック 1px、つまみ 9px 円
- 操作可能条件: `phase === 'initial'` のみ
  - それ以外では `disabled`、ラッパに `.disabled` クラスを付け不透明度 0.25
- 値変更時に `currentN` を更新し、表示数値（`#n-display`）を反映、`reset()` を実行

### 4.3 Play / Pause ボタン（`#play-btn`）
- 円形 36×36、白（`rgba(255,255,255,0.55)`）の枠線 0.75px
- アイコン:
  - 'play' 状態 → `<polygon points="4,3 4,11 11,7"/>`（▶、塗りつぶし）
  - 'pause' 状態 → `<line>` 2本（∥、線描画）
- クリックで `togglePlay()`:
  - `'initial'` または `'paused'` → `start()` に遷移
  - `'building'` → `pause()` に遷移
  - `'developing'` または `'done'` → 何もしない
- `phase === 'developing' | 'done'` のとき `disabled`

### 4.4 リセットボタン（`#reset-btn`）
- 円形 36×36、リトライアイコン（円弧＋矢印）
- いつでも有効（disabled にならない）
- クリックで `reset()`:
  - `phase` を `'initial'` に戻す
  - `pausedAt = 0`、`animFrame` キャンセル
  - Play ボタンを再有効化（`playBtn.disabled = false`）、Play アイコンへ
  - `filledCells` を空に、`setupPendulums()` と `preComputeFillSchedule()` を再実行
  - `renderBuildFrame(0, false)` で初期描画
  - `updateUI()` で UI 状態同期

### 4.5 共有ボタン（`#share-btn`）
- 円形 36×36、X 形（交差線）アイコン
- `phase === 'done'` のときのみ有効
- クリックで Twitter intent URL を新タブで開く:
  - URL: `https://twitter.com/intent/tweet?text=<encoded text>&url=<encoded url>`
  - text: `振りコードでQRコードを作成しました！\n#振りコード`
  - url: `window.location.href`
  - 開き方: `window.open(intentUrl, '_blank', 'noopener,noreferrer')`
- QR 画像は共有しない、Wikipedia API は呼ばない

## 5. 状態遷移（phase）
状態列挙は `types.md` の Phase enum を参照。

```
initial  --start-->  building
building --pause-->  paused
paused   --start-->  building
building --(全hits完了)-->  developing  (Play 無効)
developing --(進捗1.0)-->   done        (Play 無効、Share 有効)
* --reset-->  initial   (任意状態から)
```

各遷移時の UI 更新:
- `start()`: Play アイコンを Pause に切替、`updateUI()`、`loop()` 開始
- `pause()`: Play アイコンを Play に切替、`cancelAnimationFrame`、`pausedAt = 経過秒` を保存
- developing 入り: Play ボタン disabled
- done 入り: Play ボタン disabled、`setPlayIcon('play')`、`updateUI()`
- reset: Play ボタン有効化、Play アイコンに戻す

## 6. 参照座標系とレスポンシブ
- 定数:
  - `REF_W = 160`
  - `REF_H = 320`
  - `LAYOUT = { pivotY: 50, L: 180, qrSide: 120, qrTop: 80 }`
- スケール: `scale = frameW / REF_W`
- 参照→CSS px 変換:
  - `rx(x) = frameX + x * scale`
  - `ry(y) = frameY + y * scale`
  - `rs(len) = len * scale`
- `getLayout()` 戻り値（CSS px）:
  - `pivotX = rx(REF_W / 2)`（画面中央）
  - `pivotY = ry(LAYOUT.pivotY)`（参照Y=50）
  - `L = rs(LAYOUT.L)`（参照長 180）
  - `qrSide = rs(LAYOUT.qrSide)`（参照辺 120）
  - `qrX = rx((REF_W - LAYOUT.qrSide) / 2)`（参照X=20）
  - `qrY = ry(LAYOUT.qrTop)`（参照Y=80、QR下端は参照Y=200）
- DPR:
  - `dpr = window.devicePixelRatio || 1`
  - canvas 内部解像度 `viewW * dpr` × `viewH * dpr`
  - `ctx.setTransform(dpr, 0, 0, dpr, 0, 0)` を 1 度設定し、以降の描画は CSS px 座標で行う
- リサイズ時:
  - viewport 計測 → frame 計算 → canvas 解像度更新 → ツールボックス位置更新
  - `phase` に応じて再描画:
    - `'initial' | 'paused'` → `renderBuildFrame(t, false)`（t は paused 時の経過秒、initial 時は 0）
    - `'done'` → `renderDevelop(1)`
    - `'developing'` → 次フレームで描画される

## 7. 振り子の物理

### 7.1 定数
- `INITIAL_ANGLE = 0.35`（rad、初期振れ角・最大振れ角）
- `T_MAX = 2.0`（秒、最も遅い振り子の周期）
- `N0 = 12`（周期係数）
- `currentN`（1〜30、デフォルト 21）

### 7.2 各振り子のパラメータ
振り子インデックス `i` (0 始まり) に対し:
- `factor = 1 + i / N0`
- 周期 `T_i = T_MAX / factor`
- ひも長 `L_i = layout.L / (factor * factor)`
  - 注: 振り子の周期 T は紐長の平方根に比例するため、`L ∝ factor⁻²` で `T ∝ factor⁻¹` が成立する関係
- 紐長は `syncPendulumLengths()` でリサイズ時に再計算される（factor は不変、layout.L のみ更新）

### 7.3 振動式（時刻 t、building 中の経過秒）
- `angle(t) = INITIAL_ANGLE * cos(2π * t / T_i)`
- ボブ位置:
  - `bobX = pivotX + L_i * sin(angle)`
  - `bobY = pivotY + L_i * cos(angle)`

### 7.4 ボタン位置
各振り子のボタンは振動可能範囲の片側端に固定配置:
- `lx = pivotX - L_i * sin(INITIAL_ANGLE)`
- `ly = pivotY + L_i * cos(INITIAL_ANGLE)`

## 8. QR 生成

### 8.1 ライブラリと正常パス
- 使用ライブラリ: `qrcode-generator@1.4.4`（CDN: cdnjs）
- 生成パラメータ: `qrcode(3, 'L')`（型番 3、誤り訂正レベル L）
- 入力: `QR_URL = 'https://ja.wikipedia.org/wiki/Special:Random'`
- 取得値:
  - `qrSize = qr.getModuleCount()`（型番3 では通常 29）
  - `darkCellIndices`: 全 (r, c) を走査し `qr.isDark(r, c)` の真値だけを `r * qrSize + c` で push

### 8.2 フォールバック挙動（外部依存失敗時）
- 条件: `typeof qrcode === 'undefined'` または `qrcode(3,'L')` 系で例外
- 動作:
  - `qrSize = 29` を仮置き
  - `Math.random() < 0.52` で各セルを暗判定して `darkCellIndices` を生成
  - `console.warn('QR generation fallback', e)` のみ
  - **UI 上の通知はない**（ユーザーは失敗を知らずに進む）
- 注: フォールバックで生成される図柄は QR 規格を満たさず読み取り不能
- `conventions.md` のエラー方針との不一致は監査の観察対象（モジュール3 で扱うか議論）

## 9. セル充填スケジュール

### 9.1 アルゴリズム（`preComputeFillSchedule`）
1. `fillOrder = shuffle(darkCellIndices)`（Fisher–Yates シャッフル）
2. `totalCells = fillOrder.length`
3. 各 pendulum `p` について k=1..totalCells で候補イベントを生成:
   - `events.push({ t: (2k - 1) * p.T / 2, idx: p.idx })`
4. `events` を `t` 昇順にソート
5. 先頭 `totalCells` 個を `selected` として採用
6. `selected[gi]` を `pendulums[evt.idx].hits` に push:
   - `{ t: evt.t, cellIdx: fillOrder[gi] }`

### 9.2 性質
- ヒット時刻 `(2k-1) * T / 2` は周期 T の各「半周」境界（ボタン位置を通過する瞬間）
- 短周期（高 i）の振り子ほど早く多くのヒット候補を持ち、結果的に多くのセルを担当する
- 最終的に `pendulums[i].hits` は時刻昇順で並ぶ
- `hits` を消化し終えた振り子は `alive = false` になる（描画から除外）

## 10. 描画仕様

### 10.1 色（COLORS）
- `bg`: `(0, 0, 0)`（黒）
- `cellBuild`: `(30, 30, 30)`（building 中のセル色）
- `cellFinal`: `(255, 255, 255)`（完成 QR のセル色）

### 10.2 building / paused / initial（`renderBuildFrame`）
描画順:
1. 背景塗り（`bg`）で全画面クリア
2. `filledCells` の各セルを `cellBuild` で塗る
   - `cell = qrSide / qrSize`
   - 座標は `Math.round` で整数化し、隣接セル間の隙間を防ぐ
3. 生存中の各振り子について:
   - 紐: `rgba(255,255,255,0.5)`、`lineWidth = 0.7`
   - ボブ: 白、半径 5.5
   - ボタン: 白枠（`strokeRect`）、辺 `8 + flash*4`、`lineWidth = 1`
   - `advanceFlash` 引数が真なら、各振り子の `flash` を `Math.max(0, flash - 0.04)` で減衰
4. 生存中の振り子が 1 本でもあれば支点を白点（半径 2.5）で描画

### 10.3 developing / done（`renderDevelop(progress)`）
1. 背景塗り（`bg`）で全画面クリア
2. セル色 = `lerp(cellBuild, cellFinal, progress)`（成分ごと線形補間）
3. `filledCells` の各セルをそのセル色で塗る
4. 振り子・支点は描画しない

### 10.4 ヒット処理（`tick` 内、building のみ）
- 各 pendulum で `p.hitPointer` から `t <= simT` の hits を消化
- 消化中に `filledCells.add(cellIdx)`、`hitPointer++`
- このフレーム中に 1 回でも消化したら `p.flash = 1.0`
- `hitPointer >= hits.length` で `p.alive = false`
- 全 pendulum の `alive` が false になったら `phase = 'developing'`、`developStart = performance.now()`、Play 無効化

## 11. 現像アニメ

- `DEVELOP_HOLD = 500` ms
- `DEVELOP_DURATION = 2000` ms
- `elapsed = performance.now() - developStart`
- `elapsed < DEVELOP_HOLD` の間: `renderDevelop(0)`（cellBuild のまま黒寄りグレーで保留）
- それ以降:
  - `progress = min(1, (elapsed - DEVELOP_HOLD) / DEVELOP_DURATION)`
  - `renderDevelop(progress)`
  - `progress >= 1` で `phase = 'done'`、Play 無効、Play アイコン化、`updateUI()`

## 12. 共有機能
- 仕様: 4.5 共有ボタンの記述に従う
- QR 画像の同梱・Wikipedia API 呼び出しは行わない
- 共有ボタン本体の表示は phase に依らず可視。ただし `'done'` 以外は `disabled` で不透明度 0.25

## 13. 外部依存
| 種別 | リソース | 取得元 |
| --- | --- | --- |
| JS | `qrcode-generator@1.4.4` | cdnjs |
| Web Font | JetBrains Mono (300, 400) | Google Fonts |
| 代替フォント | ui-monospace, 'SF Mono', Menlo, monospace | OS フォント |

ローカル同梱は行わない（モジュール3 以降で議論される可能性あり）。

## 14. 既知の挙動・制約
- 完全静的（サーバ無し）。GitHub Pages にそのまま配置可能
- フォールバック QR は読み取り不能（観察）
- `currentN = 1` でも全ヒットが 1 本に集中するため、暗セル数次第では完成までに時間がかかる
- リサイズ時、`building` 中は `renderBuildFrame(0, false)` が即時に呼ばれるため振り子が一瞬初期位置に戻って描画され、次の loop フレームで現時刻に追いつく。`developing` 中は resize 内で再描画されず、次の loop フレームで描画される（観察）
- Math.random によるシャッフルとフォールバック生成のため、結果は再現性なし
