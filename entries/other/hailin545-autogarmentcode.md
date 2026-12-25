---
name: "AutoGarmentCode"
genre: "other"
url: "https://github.com/HaiLin545/AutoGarmentCode"
flags: ["unverified"]
risk_notes: "添付READMEの見出しと内部リンクは上流のGarmentCodeを指している。対象リポジトリ固有のファイル構成との一致は確認できていない。APIの利用料金・対応モデル・利用条件は不明。"
repo: "HaiLin545/AutoGarmentCode"
stars: 1
forks: 0
open_issues: 0
size_kb: 28428
language: "Python"
created: "2026-03-01"
updated: "2026-03-23"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2136137325587620042"]
fetched_at: "2026-12-25T01:19:02.891890+00:00"
---

# AutoGarmentCode

## 出来ること

- 添付READMEによると、衣服画像からSMPLの体型計測をsmpl.yamlに、VLM/LLMによる設計パラメータをdesign.yamlに出力する。両ファイルから型紙を生成し、任意でシミュレーションを実行できる。

## 目的・背景

- READMEはGarmentCodeの型紙構築に画像入力をつなぐ拡張として説明している。体型と設計の入力を分け、パラメータを変更して型紙を再生成する構成。

## 依存関係

- 基本のGarmentCode環境、openai、pyyaml、兄弟ディレクトリのSMPL推定スクリプト、ビルド済みGarmentMeasurementsを準備する。OpenAI互換APIの設定が必要。

## 実行条件

- READMEはBashスクリプトをリポジトリのルートから実行する手順を示す。work/agent.sh、work/garmentcode.sh、work/get_body.shのローカルパスを環境に合わせて変更する。OSの正式な対応範囲は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 基本環境と依存関係を準備し、work/agent.pyのAPI設定を編集する。単画像は `bash ./work/run.sh`、一括処理は `bash ./work/run_batch.sh`。個別実行は `bash ./work/get_body.sh <img_path> <output_dir>`、`bash ./work/agent.sh <img_name> <output_dir>`、`bash ./work/garmentcode.sh <output_dir> [sim]` の順。

## 変更履歴

- 2026-12-25: 初回登録
