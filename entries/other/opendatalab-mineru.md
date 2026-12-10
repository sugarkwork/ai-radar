---
name: "MinerU"
genre: "other"
url: "https://github.com/opendatalab/MinerU"
repo: "opendatalab/MinerU"
license: "unknown"
stars: 85029
language: "Python"
created: "2024-02-29"
updated: "2026-12-10"
forks: 6999
open_issues: 13
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 202041
archived: false
flags: ["unverified"]
risk_notes: "投稿には複雑なPDFやスキャン資料の処理に関する説明がありますが、添付されたREADMEの範囲では、その効果を独立に確認できません。READMEに記載された機能・手順も実環境での動作は未確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/naka_1717/status/2121175122924986374"]
fetched_at: "2026-12-10T15:22:24.583388+00:00"
---

# MinerU

## 出来ること

- 公式READMEでは、PDFのほか、スキャン・撮影画像、Word、PowerPoint、Excelなどを解析対象として挙げています。CLIでPDFをMarkdownに出力する例として `mineru-kit parse document.pdf -o document.md --tier standard` が掲載されています。解析品質や速度はティア、入力文書、実行環境に依存します。

## 目的・背景

- 文書の解析結果をエージェントのワークフローやPython SDKから利用する方法がREADMEに掲載されています。READMEは、WebUIで元文書と解析結果を並べて確認し、相互に移動できる機能も説明しています。

## 依存関係

- 手動インストール手順はPython 3.11以上3.15未満を指定しています。READMEには `uv` を使って仮想環境を作成し、`mineru>=4.0,<5` をインストールする手順があります。

## 実行条件

- READMEはWindows、Linux、macOSでのCPU推論に対応すると記載し、対応するIntel、AMD、NVIDIA、Apple Silicon GPUでの推論にも言及しています。高速なNVIDIA向け構成ではLinuxのvLLMまたはWindowsのLMDeployを使う拡張モジュールが案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、Python 3.12で仮想環境を作成して有効化し、`uv pip install -U "mineru>=4.0,<5"` を実行します。その後、`mineru-kit parse document.pdf -o document.md --tier standard` で解析します。これはREADME掲載の手順であり、実環境での実行確認はしていません。

## 変更履歴

- 2026-12-10: 初回登録
