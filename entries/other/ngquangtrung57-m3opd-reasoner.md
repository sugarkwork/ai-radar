---
name: "M³OPD-Reasoner"
genre: "other"
url: "https://github.com/ngquangtrung57/M3OPD-Reasoner"
flags: ["unverified"]
risk_notes: "性能値は著者の報告。独立実測は行っていない。READMEの訓練構成は各ノードにH100 80GBを8基、計4ノードを使用する。推論時の必要VRAMは添付READMEに記載がない。"
repo: "ngquangtrung57/M3OPD-Reasoner"
stars: 8
forks: 0
open_issues: 1
size_kb: 1069
language: "Python"
created: "2026-11-17"
updated: "2026-11-18"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2123461307257196986"]
fetched_at: "2026-12-25T04:40:30.973327+00:00"
---

# M³OPD-Reasoner

## 出来ること

- Qwen3.5-9Bから画像STEM・画像知覚・動画のGSPO教師を訓練し、MOPDで単一の生徒モデルに蒸留した後、MixRLで追加学習する。学習設定、報酬関数、データ変換、チェックポイント統合スクリプトを提供する。

## 目的・背景

- 領域別の教師の能力を単一の視覚言語モデルに統合する研究用レシピ。著者は21ベンチマークの平均精度をベース69.4%、生徒75.2%、追加学習後75.9%と報告している。

## 依存関係

- Python 3.12、CUDA 12.8。verl v0.9.1と固定コミットのlmms-engineに同梱パッチを適用する。分散学習にはRayを使用する。推論例はvLLM。

## 実行条件

- READMEの訓練構成は4ノード、各8基のH100 80GB。MOPDは学習2ノード、ロールアウト1ノード、教師1ノードを使用する。主レシピはSFTを実施せず、RLデータを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- requirements.txtをインストールし、scripts/setup_third_party.shで依存先を準備する。BASE_MODEL、DATA_DIR、CKPT_DIRを設定し、README記載のデータセットを取得してm3opd.data.prepareで変換する。訓練する場合は各ノードでscripts/ray_start.shを起動し、ノード0でscripts/train_rl.shを実行する。各段階の終了後にscripts/merge_rl.shで統合する。推論例は vllm serve ngqtrung/M3OPD-Reasoner-9B --max-model-len 40960。

## 変更履歴

- 2026-12-25: 初回登録
