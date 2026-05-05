# 共通規約

本プロジェクト全体で共有する規約をまとめる。各モジュールはこの規約に従って実装・記述する。

## 命名規約
- JavaScript の変数・関数: `camelCase`
- JavaScript の不変な定数: `UPPER_SNAKE_CASE`
- JavaScript の状態 enum: 文字列リテラル小文字（例: `'initial'`, `'building'`）
- CSS のクラス・ID: `kebab-case`
- HTML/CSS/JS ファイル名: `kebab-case`（`index.html` は予約）
- ドキュメント (`*.md`): `kebab-case`（`README.md` は GitHub 慣例により大文字を例外として許容）

## ファイル・ディレクトリ規則
- アプリの起動ファイルは `index.html` 単一（GitHub Pages のルートで読み込まれる）
- ドキュメント類は `docs/` 配下
- `docs/spec.md` を仕様の唯一の正として扱う
- 補助スクリプト・ビルドツール・テストフレームワークは導入しない（シングルHTML完結を維持）

## コメント方針
- 「なぜ」を書く。「何をするか」は識別子と構造で示す
- 自明な処理にコメントを付けない
- 仕様書（`spec.md`）に書くべき内容をコードコメントに重複させない
- 言語は日本語または英語のいずれか。既存コードに合わせる

## import / export 方式
- JavaScript は `<script>` タグ内 IIFE で完結する
- ES Modules は使用しない（GitHub Pages のシンプルな提供を維持するため）
- 外部依存は CDN 経由のみ。現状: `qrcode-generator@1.4.4`、Google Fonts (JetBrains Mono)

## エラーハンドリング方針
- 外部依存（CDN）の読み込み失敗時の挙動は `spec.md` で定義する
- 例外は `console.warn` / `console.error` で記録する
- ユーザーが状況を判断できなくなる silent fallback は避ける
- ただし「QR生成のフォールバック」など、現状コードで意図的に採用されている挙動は spec で確認のうえ維持／変更を判断する

## 型・状態定義
- 形式的な型定義は `docs/types.md` を参照する
- TypeScript は導入しない
- 必要に応じて JSDoc を併用してよい（強制ではない）
