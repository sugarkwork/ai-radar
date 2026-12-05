---
name: "PixelDraw"
genre: "mcp-server"
url: "https://github.com/HHpetra/PixelDraw"
repo: "HHpetra/PixelDraw"
stars: 15
forks: 5
open_issues: 0
size_kb: 881
language: "Rust"
created: "2026-09-07"
updated: "2026-11-07"
archived: false
license: "MIT"
commits_30d: 12
commits_90d: 36
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/dextune/status/2119755631368249481"]
fetched_at: "2026-11-24T18:11:49.154822+00:00"
---

# PixelDraw

> 出典の確認日時: 2026-11-24 18:11 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- MCPクライアント上のAIアシスタントが、1〜128ピクセルのキャンバスに座標を指定して図形やピクセルスタンプを描きます。24色・144色・221色のMARDパレット、プレビュー、undo、PNG保存に対応するとREADMEは説明しています。これは画像生成モデルではなく、写真変換や全機能を備えた画像編集ソフトでもありません。

## 目的・背景

- テキストから画像を生成する方式ではなく、明示的な座標と限定パレットで小さなアイコンやピクセルアートを描くためのツールです。READMEのギャラリー作例は既存の出力例であり、同じモデル出力を保証しないと記載されています。

## 依存関係

- 描画コマンドの実行はPixelDrawが担い、モデルはMCPクライアント側が用意します。バイナリ利用時はRust、Cargo、Git、別個のモデルランタイムは不要とREADMEにあります。利用にはstdio接続に対応したMCPクライアントが必要です。

## 実行条件

- Windows x64、glibc 2.35以降のLinux x64、macOS Apple Silicon、macOS Intel向けのアーカイブが案内されています。Rustからビルドする場合はRust 1.96.1以降が必要です。バイナリはコード署名・公証されていないとREADMEに記載されており、チェックサムは完全性を検証するもので配布者の身元確認にはならないとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、Releasesから利用OS向けアーカイブを取得・展開し、実行ファイルの絶対パスと出力先をMCPクライアント設定に登録して、クライアントを再起動または再読込します。クライアントに「MCPツールで32×32のピクセルアートを描いて」と依頼し、プレビューを確認して調整後、save_imageでPNGを保存します。READMEにはOpenCode設定例と、Windows PowerShell・Linux/macOSの実行例があります。

## 変更履歴

- 2026-12-05: 初回登録
