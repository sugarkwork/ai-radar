---
name: "Qwen3.5-0.8B in x86-64 assembly"
genre: "model-serving"
url: "https://github.com/suayptalha/qwen3_5-assembly"
repo: "suayptalha/qwen3_5-assembly"
license: "Apache-2.0"
stars: 11
language: "Assembly"
created: "2026-11-08"
updated: "2026-11-08"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 49
archived: false
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2119644659186110760"]
fetched_at: "2026-11-23T01:38:17.309621+00:00"
---

# Qwen3.5-0.8B in x86-64 assembly

> 出典の確認日時: 2026-11-23 01:37 UTC ～ 2026-11-23 01:38 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Qwen3.5-0.8Bのテキスト推論をLinux x86-64 CPUで実行する。トークナイザー、Unicode正規化、チャットテンプレート、モデルのforward pass、サンプリング、テキスト復号をx86-64アセンブリで実装。対話モードと単発プロンプトを利用できる。画像入力には対応しない。

## 目的・背景

- READMEの報告では、Google ColabのAMD EPYC 7B12上で、指定された1つの19トークンプロンプトと32トークン出力の2回測定において、アセンブリ版の中央値は6.51 tok/s、比較対象のTransformers/PyTorchは4.34 tok/s。重み形式、キャッシュ状態、実行時負荷など条件が異なりうるため、一般的な速度差を示す結果ではない。

## 依存関係

- 実行ファイルは静的リンクで、READMEによれば実行時にPython、libc、GPU、MLフレームワークを使わず、Linux syscallを利用する。チェックポイントとトークナイザーテーブルは別ファイル。モデルのダウンロードは約1.75 GB。

## 実行条件

- Linux x86-64、AVX2およびFMA対応CPUが必要。ビルドにはGNU assembler/GCC、make、curl、sha256sum、Python 3.11以降が必要。Pythonはチェックポイントオフセットとトークナイザーテーブルの生成に使う。プロンプトは有効なUTF-8であること。会話と出力の合計は終端トークン分を含め262,144トークン以内。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `bash scripts/download_model.sh` でチェックポイントとトークナイザーを取得・チェックポイントのSHA-256を検証し、`make` でデータを生成してビルド、`./build/qwen --chat` で対話を開始する。単発実行例は `./build/qwen 'Hello! Introduce yourself briefly.' 32`。

## 変更履歴

- 2026-12-05: 初回登録
