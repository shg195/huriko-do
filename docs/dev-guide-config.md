# dev-guide 設定

## 部分監査モード
毎回確認してから実行（モジュール完了時に AskUserQuestion で実行可否を確認する）

## 公開・配布予定
- 種別: Web
- デプロイ先: GitHub Pages
- 補足: 完全静的シングルHTML（外部依存はCDN経由の `qrcode-generator` と Google Fonts (JetBrains Mono) のみ）

## ドキュメント構成方針
- UI仕様も `docs/spec.md` に統合する（`docs/design.md` は作成しない）
- 共通型定義は `docs/types.md`、規約は `docs/conventions.md`

## 共有ボタンの方針
- 現状維持（X intent + ツール自体のURLをシェア、画像なし）
- 拡散モチベーションの源泉は「他人の引いたランダムQR」ではなく「ツール体験そのもの」と判断
