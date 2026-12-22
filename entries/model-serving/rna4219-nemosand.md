---
name: "NemoSand"
genre: "model-serving"
url: "https://github.com/RNA4219/NemoSand"
flags: ["unverified"]
risk_notes: "性能改善と測定値は作者の報告。提示されたREADMEでは実用性・再現性を独立確認できない。ライセンスはMITNC-1.0の表示があるが、LICENSE本文は未確認。元投稿のモデル名とREADMEの記載に差があるため、README記載の構成を採用した。 GitHub APIでライセンスを確認できていません。"
repo: "RNA4219/NemoSand"
stars: 1
forks: 0
open_issues: 0
size_kb: 1476
language: "Python"
created: "2026-12-20"
updated: "2026-12-21"
archived: false
license: "unknown"
commits_30d: 6
commits_90d: 6
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/rna4219/status/2134916351156527396"]
fetched_at: "2026-12-21T09:02:12.721637+00:00"
---

# NemoSand

## 出来ること

- 作者によれば、異なるLLM間でEngramの検索テーブルを利用するためのトークナイザー変換と射影を提供する。CLIでハッシュ計算、付属実験結果の監査、Q8_0行の検査ができる。llama.cpp向けパッチとアダプター学習スクリプトも含む。

## 目的・背景

- 凍結した受け手モデルに別モデルの条件付きメモリを接続する実験。READMEではDeepSeek-V4.1-Flash-1214からNemoChonk-Nano-95B-A7B-Previewへの移植を説明する。作者はMXFP4のAA-Omniscience-100で正答率14%から18%への変化を報告している。一般的な性能向上は未確認。

## 依存関係

- 基本CLIはPython 3.10以上の標準ライブラリのみ。任意の学習・開発用extrasにはnumpy、torch、pytestを使用。GGUFチェックポイントと第三者の評価用データは別途取得する。

## 実行条件

- 基本デモと結果監査にはモデル重み不要。Q8_0行の検査にはドナーGGUFが必要。ランタイム統合手順はllama.cpp b13522を対象とする。GPUメモリ153 MiBという値は作者の対象構成での報告。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、リポジトリをcloneしてNemoSandへ移動し、`python -m pip install -e .` で導入する。`nemosand hash-demo --pieces attribute - specifier - sequence --pretty` でハッシュデモ、`nemosand audit-results --results-dir results --pretty` で付属結果を確認する。

## 変更履歴

- 2026-12-22: 初回登録
