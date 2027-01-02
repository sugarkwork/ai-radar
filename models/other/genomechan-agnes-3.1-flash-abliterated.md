---
name: "Agnes-3.1-Flash-abliterated (BF16)"
genre: "other"
url: "https://huggingface.co/genomechan/Agnes-3.1-Flash-abliterated"
model: "genomechan/Agnes-3.1-Flash-abliterated"
license: "apache-2.0"
downloads: 0
likes: 1
created: "2027-01-01"
updated: "2027-01-01"
flags: ["unverified"]
risk_notes: "カード掲載の評価値は作者による報告で、独立実測ではない。元投稿のQ4_K_XL・Q3_K_XL・IQ2_Sの量子化別評価値は別のGGUF配布物についての投稿者の主張であり、このBF16モデルの評価値ではない。量子化版の性能や投稿者の測定結果はこのページでは確認していない。"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/rS_alonewolf/status/2139179383005057371"]
fetched_at: "2027-01-02T02:39:05Z"
---

# Agnes-3.1-Flash-abliterated (BF16)

## 出来ること

- モデルカードでは、拒否応答を減らす重み直交化を適用したAgnes-3.1-FlashのBF16ベースモデルとして説明されている。後段の量子化やファインチューニングの基盤として案内され、Transformersでのロード例も掲載されている。

## 目的・背景

- 作者は、4-stream Hyper-Connectionsに対応する独自手順として、拒否方向の抽出と良性活性方向への直交化、良性プロンプトのKL制約を用いた層ごとの強度探索を行ったと説明している。20B PLEテーブル、Vision Tower、MTP重みは変更していないとの記載がある。

## 収録ファイル

- 対象リポジトリはBF16のSafetensorsモデル。元投稿で触れられた16/24/32GB向けGSQ-RCO GGUFは別リポジトリとしてモデルカードから案内されており、その評価値をこのBF16モデルの値として扱わない。

## 実行条件

- モデルカードのTransformers例はtransformers >= 5.26、trust_remote_code=True、PyTorch BF16、device_map="auto"を指定している。モデルカードにはvLLMおよびSGLangでの起動例もある。GPU要件や環境別の動作は対象モデルカードから確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのQuickstartでは、AutoProcessor.from_pretrainedとAutoModelForCausalLM.from_pretrainedで対象モデルを読み込む。trust_remote_code=Trueが必要と記載されている。

## 変更履歴

- 2027-01-02: 初回登録
