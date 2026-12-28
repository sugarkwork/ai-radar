---
name: "Superintelligence 1"
genre: "model-serving"
url: "https://github.com/CyberTofue/Superintelligence-1"
repo: "CyberTofue/Superintelligence-1"
license: "Apache-2.0"
stars: 337
language: "Python"
created: "2026-12-22"
updated: "2026-12-27"
forks: 25
open_issues: 3
commits_30d: 79
commit_cadence: "daily"
commits_90d: 79
size_kb: 3115
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はモデルがBlock AttnResを備えると述べるが、READMEによると公開済みv1.1.0のHugging Face重みはこの更新前に標準残差で学習されている。Block AttnResは新規scratch runのconfig.pyで既定有効とされる。 README記載のベンチマーク値や性能比較はリポジトリ作者の報告で、独立検証は確認していない。投稿はBlock AttnResをモデルの特徴として述べるが、READMEでは公開済みv1.1.0の重みはBlock AttnRes導入前に標準残差で学習したと説明している。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/TiagerBao/status/2137428490723135721"]
fetched_at: "2026-12-28T11:38:21.620540+00:00"
---

# Superintelligence 1

## 出来ること

- READMEでは、72.9Mパラメータ・20Bトークンで学習した言語モデル、事前学習からSFT、SAPO/GRPO等による強化学習までのコード、推論時の推論深度設定を説明している。GSM8Kなどのベンチマーク値も掲載されているが、これらは作者による報告。

## 目的・背景

- 小規模な推論言語モデルの学習工程と評価を公開し、学習や再現に使える構成を提示するリポジトリ。READMEはモデルを「frontier reasoning language model」と表現し、性能比較を主張している。

## 依存関係

- READMEのベンチマーク再実行例は`lm-eval`と`accelerate`をインストールし、`pretrained=plasmova/Superintelligence-1`、`trust_remote_code=True`、`dtype=bfloat16`を指定する。PyTorch 2.4以上をバッジに記載。

## 実行条件

- READMEのバッジにはPython 3.10以上、PyTorch 2.4以上、コンテキスト長2Kとある。学習は単一GPUとDDPに対応するとREADMEは説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ベンチマーク例：`pip install lm-eval accelerate`の後、README記載の`lm_eval --model hf --model_args pretrained=plasmova/Superintelligence-1,trust_remote_code=True,dtype=bfloat16 --tasks arc_easy,arc_challenge,hellaswag,piqa,winogrande,sciq --batch_size 64`を実行する。

## 変更履歴

- 2026-12-28: 初回登録
