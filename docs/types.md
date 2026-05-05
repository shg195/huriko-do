# 共通型定義

このプロジェクトで使用する主要なデータ型・enum を定義する。
動作の詳細仕様は `spec.md` を参照。

## Phase（アプリ状態 enum）

```
phase: 'initial' | 'building' | 'paused' | 'developing' | 'done'
```

| 値 | 意味 |
| --- | --- |
| `initial` | 初期状態。スライダー操作可、再生待ち |
| `building` | 振り子振動中、QRセル充填中 |
| `paused` | 一時停止中 |
| `developing` | 現像アニメ中（grey → white） |
| `done` | QR完成。共有ボタン有効 |

## Pendulum（振り子1本）

```
{
  idx: number;        // 0始まりのインデックス
  L: number;          // ひもの長さ（CSS px、参照座標系のスケール後の値）
  T: number;          // 周期（秒）
  hits: Hit[];        // 充填予定セル
  hitPointer: number; // 次に処理するヒットの位置
  alive: boolean;     // 生存中（hits を消化中）
  flash: number;      // ボタンフラッシュの強度（0〜1）
}
```

## Hit（ヒットイベント）

```
{
  t: number;       // ヒット時刻（秒、シミュレーション開始からの経過）
  cellIdx: number; // QRグリッド上のセル番号（row * qrSize + col）
}
```

## Layout（描画レイアウト計算結果）

```
{
  pivotX: number;  // 振り子の支点 X（CSS px）
  pivotY: number;  // 振り子の支点 Y（CSS px）
  L:      number;  // 基準ひも長（CSS px）
  qrSide: number;  // QR描画領域の一辺（CSS px）
  qrX:    number;  // QR左上 X（CSS px）
  qrY:    number;  // QR左上 Y（CSS px）
}
```

## Color（RGB色値）

```
{ r: number; g: number; b: number }
```

各成分は 0〜255 の数値。描画時に `rgb(r,g,b)` 文字列に変換する。
