---
name: "Implicit Neural Tokenizers (INTs)"
genre: "other"
url: "https://github.com/bminixhofer/implicit-neural-tokenizers"
flags: ["unverified"]
risk_notes: "GPUでの学習はREADMEによればエンドツーエンド未検証。対応自然言語・日本語対応とライセンス条件は添付READMEからは確定できない。投稿の正答率・成功率の数値は添付READMEでは確認できないため掲載しない。 GitHub APIでライセンスを確認できていません。"
repo: "bminixhofer/implicit-neural-tokenizers"
stars: 16
forks: 3
open_issues: 0
size_kb: 1076
language: "Python"
created: "2026-12-16"
updated: "2026-12-17"
archived: false
license: "unknown"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/rS_alonewolf/status/2133928016652927309"]
fetched_at: "2026-12-23T10:48:10.924158+00:00"
---

# Implicit Neural Tokenizers (INTs)

## 出来ること

- トークナイザ埋め込みから語彙と分割関数を復元し、静的なトークナイザとして保存できる。READMEではINTとLLMを共同学習する実装と、GPT-2由来の埋め込みを使う推論例を紹介している。

## 目的・背景

- 著者は、分割方法をLLMと共同最適化するため、64次元の埋め込みで条件付けしたニューラルモデルを使用する。復元後の分割にはキャッシュしたスコアによるViterbi復号を使うと説明している。

## 依存関係

- 単体推論はtorchとtransformers。学習にはtorchax、JAX/XLA、PyO3のRust拡張、修正版tokenizersとtorchaxが必要。詳細はロックファイルとREADMEを参照。

## 実行条件

- READMEによると単体推論はCPU/GPU対応。学習はPython 3.12環境を使用し、論文の学習はCloud TPU v4で実施。CUDA 12用ロックファイルはあるがGPU学習の全工程は未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの推論例ではAutoModel.from_pretrained("benjamin/int-1000", trust_remote_code=True)でモデルを読み込み、model.to_embedding("openai-community/gpt2")から得た埋め込みをmodel.from_embeddingに渡す。tok.encodeで符号化し、tok.save_pretrainedで保存する。リモートコードを許可する設定のため、実行前に内容を確認する。学習環境の構築とCPUテストはREADMEのEnvironment and installationを参照。

## 変更履歴

- 2026-12-23: 初回登録
