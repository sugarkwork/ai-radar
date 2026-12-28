---
name: "SenseNova-Loop-9B"
genre: "coding-agent"
url: "https://huggingface.co/sensenova/SenseNova-Loop-9B"
model: "sensenova/SenseNova-Loop-9B"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "公式モデルカードではTransformersの依存関係例として transformers 5.18.0、PyTorch 2.11.0、CUDA 13.0を挙げているが、記載の一部はPreview環境の確認値。推論エンジンごとの対応条件はモデル版・実装に依存する。日本語の機能対応は確認できず、非対応とは判断できない。"
downloads: 8382
likes: 661
created: "2026-11-17"
updated: "2026-12-02"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2125500559805362685"]
fetched_at: "2026-12-28T18:16:33Z"
---

# SenseNova-Loop-9B

## 出来ること

- 公式モデルカードによると、テキストと画像を入力し、テキストを生成する。複雑な推論、コーディング、ツール利用、マルチモーダル用途向けと説明されている。32層のうち中間24層を共有重みで2回実行し、1回のforward passで56層分の計算を行う構成。コンテキスト長は最大512K tokensと記載。これらの能力・仕様は配布者の説明であり、独立した性能確認ではない。

## 目的・背景

- 共有重みを再利用するループ型アーキテクチャと2ストリームmHCを組み合わせ、比較的小さいパラメータ数で計算深度を拡張する設計。公式カードには評価結果も掲載されているが、掲載値は配布者によるベンチマーク報告。複雑な指示追従、コーディング・エージェントタスクの一貫性、複雑な3Dシーンやアニメーションを含むWeb生成には課題があると記載されている。

## 収録ファイル

- 公式ページではBF16 Safetensors、AWQ 4-bit、およびGGUF（BF16、Q8_0、Q5_K_M、Q4_K_M）の配布を案内。対象リポジトリのライセンス表示はApache-2.0。

## 実行条件

- 公式カードのTransformers例はCUDA対応PyTorch、transformers==5.18.0、accelerate、safetensorsを使用し、カスタムモデル実装を読み込むためtrust_remote_code=Trueを指定する。単一GPU例と推論サーバーの例がある。カード記載のメモリ推定では4-bit重み・8-bit KV cacheで256Kコンテキスト時に約15 GiB GPUメモリ。実際の必要量は実行構成に依存し、ここでは実機検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例ではTransformersのpipeline("image-text-to-text", model="sensenova/SenseNova-Loop-9B", trust_remote_code=True)で画像とテキストを渡す。テキスト生成ではAutoTokenizerとAutoModelForCausalLM.from_pretrainedを使い、dtype=torch.bfloat16、device_mapを指定する例がある。サービングにはvLLM、SGLang等の例も掲載されているが、一部はSenseNova対応ブランチや特定チェックポイントを条件としている。

## 変更履歴

- 2026-12-28: 初回登録
