---
name: "Caire"
genre: "other"
url: "https://github.com/esimov/caire"
repo: "esimov/caire"
license: "MIT"
stars: 10936
language: "Go"
created: "2018-01-08"
updated: "2026-12-07"
forks: 402
open_issues: 0
commits_30d: 36
commit_cadence: "daily"
commits_90d: 85
size_kb: 92397
archived: false
flags: ["unverified"]
risk_notes: "READMEではテキスト検出に誤検出があり得ると説明している。画像ごとの調整が必要。"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/dextune/status/2120954791253991526"]
fetched_at: "2026-12-08T08:40:35.637043+00:00"
---

# Caire

## 出来ること

- 画像の重要度が低い部分をシームとして検出し、縦または横方向に縮小・拡大するGo製の画像リサイズライブラリ。比例縮小、正方形出力、顔・テキスト検出、保護マスク・除去マスク、複数形式への出力、標準入出力パイプ、ディレクトリの再帰・並行処理に対応するとREADMEに記載されている。

## 目的・背景

- READMEによると、Seam Carving for Content-Aware Image Resizingの論文に基づき、エネルギーマップから重要度の低いシームを求めて取り除き、画像をリサイズする。顔検出は検出した顔の領域を保つために使い、テキスト検出は文字領域を重要な領域として扱う機能として説明されている。

## 依存関係

- Goが必要。GUIプレビューはGioライブラリに基づき、READMEは実行前にGioのインストール要件を確認するよう案内している。顔検出にはPigoを使用する。

## 実行条件

- READMEにはGoのインストール、GOPATHの設定、$GOPATH/binをPATHに追加する手順がある。GUIプレビューは既定で有効。ディレクトリを並行処理する場合、プレビューは既定で無効になる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Goを準備し、READMEの手順に従って `go install github.com/esimov/caire/cmd/caire@latest` を実行する。顔検出を使った例は `caire -in input.jpg -out output.jpg -faceDetect=1 -perc=1 -width=20`。この例の動作は独立検証していない。

## 変更履歴

- 2026-12-08: 初回登録
