---
name: "ascii-image-converter"
genre: "other"
url: "https://github.com/TheZoraiz/ascii-image-converter"
repo: "TheZoraiz/ascii-image-converter"
license: "Apache-2.0"
stars: 3625
language: "Go"
created: "2021-05-11"
updated: "2024-04-14"
forks: 197
open_issues: 23
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 32447
archived: false
flags: ["unverified"]
risk_notes: "READMEに依存パッケージ一覧は含まれていないため、追加依存関係は不明。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/awe0_io/status/2137028971581804583"]
fetched_at: "2026-12-28T16:33:29.385261+00:00"
---

# ascii-image-converter

## 出来ること

- 画像をコンソール上のASCIIアートまたは点字アートに変換する。README記載の入力形式はJPEG/JPG、PNG、BMP、WEBP、TIFF/TIF、GIF。色表示、幅・高さの指定、文字マップの指定、点字用のしきい値やディザリングにも対応すると説明されている。

## 目的・背景

- 画像を文字で表現してコンソールに表示するCLIツール。READMEは、端末の文字サイズを小さくするか端末幅を広げると表示品質を高めやすいと案内している。

## 依存関係

- READMEにパッケージ依存関係の説明は確認できない。

## 実行条件

- READMEではWindows、Linux、macOSで利用可能と説明。点字表示には端末またはフォントのUTF-8点字文字対応が必要で、色表示には端末の24-bitまたは8-bitカラー対応が必要。Snap版はHOME外のファイルにアクセスできず、保存時の書き込みにも制約があると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Goが使える環境では `go install github.com/TheZoraiz/ascii-image-converter@latest` でインストールする手順がREADMEにある。画像を変換する基本形は `ascii-image-converter myImage.jpeg`。点字表示は `ascii-image-converter [image paths/urls] -b`、幅指定は `ascii-image-converter [image paths/urls] -W 60`。

## 変更履歴

- 2026-12-28: 初回登録
