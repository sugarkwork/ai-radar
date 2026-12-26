---
name: "AI Tracer Nazori-kun / AIトレーサー なぞり君"
genre: "other"
url: "https://github.com/FURUYAN1234/ai-tracer-nazori-kun"
repo: "FURUYAN1234/ai-tracer-nazori-kun"
license: "MIT"
stars: 3
language: "JavaScript"
created: "2026-11-25"
updated: "2026-12-26"
forks: 2
open_issues: 0
commits_30d: 47
commit_cadence: "daily"
commits_90d: 60
size_kb: 33795
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/FURUYAN123456/status/2132882219018727574"]
fetched_at: "2026-12-26T09:29:46.338058+00:00"
---

# AI Tracer Nazori-kun / AIトレーサー なぞり君

## 出来ること

- 画像を読み込んで線をトレスし、カラー原稿では元画像から色を拾って塗る機能があります。Windows版はCLIP STUDIO PAINT形式（.clip）で保存でき、SVG・PSDのベクター出力にも対応します。Web版はPNG・PSD・SVGなどをブラウザーから保存できます。

## 目的・背景

- READMEでは、元絵をペン先がなぞる工程を見ながら、線や色を再構成して編集可能なデータにするツールとして説明されています。ブラウザー内の描画処理にAIモデルや推論APIは使わないと記載されています。

## 依存関係

- WindowsランチャーはNode.js 22.15以降を利用し、CLIP保存の動作確認を通ったPython環境があれば再利用します。不足する構成要素はランチャーが取得・検証するとREADMEに記載されています。

## 実行条件

- Windowsローカル版はWindows x64またはWindows 11 ARM64に対応。初回セットアップにはインターネット接続が必要で、準備後は導入済み環境をオフラインで再利用できます。Web版はブラウザー内で動作します。.clip保存にはWindowsローカル版が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windows向けソースZIPをダウンロードして展開し、フォルダー内の `start_nazori.bat` をダブルクリックします。起動後に画像をトレスし、保存形式でCLIP STUDIO PAINT（.clip）を選択します。SVG・PSDの出力は画像プレビューで形式を選びます。

## 変更履歴

- 2026-12-26: 初回登録
