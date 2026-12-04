---
name: "NBLM2PPTX"
genre: "other"
url: "https://github.com/laihenyi/NBLM2PPTX"
repo: "laihenyi/NBLM2PPTX"
stars: 353
forks: 76
open_issues: 5
size_kb: 70812
language: "Rust"
created: "2026-01-09"
updated: "2026-11-08"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 40
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/AIExplorerTim/status/2120366417157697769"]
fetched_at: "2026-12-01T09:51:02.884643+00:00"
---

# NBLM2PPTX

## 出来ること

- NotebookLMから書き出したPDFを、背景画像と編集可能なテキスト層を分けたPPTXに変換する。macOSアプリではテキストを編集可能なテキストボックスにし、イラストを背景に残すとREADMEは説明している。オブジェクト抽出は実験的機能で、アイコンやイラストを移動可能な画像として取り出す。README記載の制限として、ハイライト色は保持されず、太字が失われることがあり、OCRが文字を誤読する場合がある。

## 目的・背景

- NotebookLMのPDF資料を、PowerPoint上でテキスト編集できる形式に変換する。READMEによると、macOSアプリはMac上でオフライン動作し、APIキー不要で、データをアップロードしない。

## 依存関係

- macOSアプリのOCRにはmacOS組み込みのVisionを使用する。テキスト除去ではLaMaをCoreML経由でGPU実行し、オブジェクト抽出にはMobileSAMを使用する。モデルは初回起動時にダウンロードされる。

## 実行条件

- macOSネイティブアプリの要件はApple Silicon。GPU推論にはmacOS 12以降が必要。モデルのダウンロード容量はREADME記載で約253 MB。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEからmacOS向けリリースページを開き、NotebookLM2PPT-notarized.zipを入手してアプリを起動する。PDFをドラッグ＆ドロップしてPPTXへ変換する。ビルドとCLIの手順はリポジトリ内のmacos-app/README.mdを参照。

## 変更履歴

- 2026-12-04: 初回登録
