---
name: "SnowAir"
genre: "other"
url: "https://github.com/CM-idea/SnowAir"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿は全機能合計約5MBと説明するが、READMEはLite本体を5MB級とし、オフラインOCR・翻訳等は別途取得する構成と説明している。 Lite版はApache-2.0で公開されているが、非公開のカスタム版Lingに依存し、公開ソースから直接ビルドできない。READMEでは実行ファイルを5MB級と説明しているが、元投稿の全機能合計約5MBという表現は確認できない。OCR・翻訳の対応言語や日本語対応はREADMEから確認できない。"
repo: "CM-idea/SnowAir"
stars: 1671
forks: 131
open_issues: 4
size_kb: 7102
language: "C++"
created: "2026-08-26"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 10
commits_90d: 100
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Chenfacai0/status/2136159470107455919"]
fetched_at: "2026-12-25T04:10:26.060774+00:00"
---

# SnowAir

## 出来ること

- 領域・全画面・スクロール長尺キャプチャ、画面録画、白板、画面への画像固定、OCR・翻訳、クリップボード履歴、画像編集を提供する。READMEによると、録画はMP4やGIF・WEBP・PNGのアニメーション出力に対応する。画面ミラーリングとスーパーアクションは専門版限定。

## 目的・背景

- 画面の記録、注釈、資料作成、文字抽出などの日常作業をWindows上でまとめて扱うためのツール。Lite版は単一実行ファイルで、専門版はQt6ベースの追加機能を提供すると作者は説明している。

## 依存関係

- Lite版の実行には非公開のカスタム版Lingが必要。オフラインOCR・翻訳は追加プラグインとして提供され、READMEはOCRにlw.PPOCR.C、翻訳エンジンにBergamotTranslatorsSharp、言語パックにMozilla Firefox Translationsを挙げている。プラグインは本体に同梱されない。

## 実行条件

- Lite版はWindows 10 1809以降またはWindows 11の64ビット環境。インストール不要。通常の設定は%AppData%\SnowAir\に保存される。同じディレクトリに空のconfig.jsonを置くと設定を携帯可能にできるが、履歴などのローカルデータは同期対象外。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ReleasesのAssetsからSnowAir-Lite.exeを取得する。2. ダブルクリックして起動する。初期状態ではトレイで待機する。3. F1でスクリーンショット、F2で録画、F3で白板を呼び出す。必要に応じて設定中心の「插件集成」でオフライン部品を追加し、「功能设置」でOCR・翻訳を有効化する。

## 変更履歴

- 2026-12-25: 初回登録
