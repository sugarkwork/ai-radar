---
name: "img2pdf"
genre: "other"
url: "https://github.com/josch/img2pdf"
repo: "josch/img2pdf"
license: "LGPL-3.0"
stars: 591
language: "Python"
created: "2012-03-29"
updated: "2026-07-01"
forks: 74
open_issues: 10
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1052
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/AIExplorerTim/status/2126492527205462305"]
fetched_at: "2027-01-02T14:22:13.013696+00:00"
---

# img2pdf

## 出来ること

- ラスター画像をPDFへ変換する。READMEによると、JPEG、JPEG2000、非インターレースで透明度のないPNG、CCITT Group 4 TIFF、単一ページ汎用符号化のJBIG2は、条件に合えば画像データを再エンコードせずPDFに格納する。それ以外の入力は色空間等に応じてPNG Paeth、CCITT Group 4またはflateで変換する。複数の画像ファイルを1つのPDFにまとめる例も掲載されている。

## 目的・背景

- READMEは、画素の色情報を保つ可逆性、可能な場合の小さい出力、再エンコードを避ける速さを優先する用途に向くと説明している。これらはREADME記載の設計説明であり、ここで独立に性能測定した結果ではない。

## 依存関係

- READMEには入力画像のメタデータ取得や必要時の変換にPIL（Pillow）を使うとある。その他の依存関係は、提示されたREADME本文からは確認できない。

## 実行条件

- Pythonパッケージとしてpipで導入する方法、Debian/Ubuntuの公式リポジトリから導入する方法、Windows向け実行ファイルの入手先がREADMEに記載されている。画像はファイルとして渡す必要がある。GUIは実験的で、Linux・Windows・macOSで動作するとREADMEにあるが、設定項目はまだ使えないと説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLIで複数画像をPDFにする例：`img2pdf img1.png img2.jpg -o out.pdf`。出力先を省略すると標準出力へ書き出す。壊れたEXIF Orientation値が原因の入力エラーには、CLIで`--rotation=ifvalid`を指定する対処例がある。

## 変更履歴

- 2027-01-02: 初回登録
