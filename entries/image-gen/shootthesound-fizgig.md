---
name: "Fizgig"
genre: "image-gen"
url: "https://github.com/shootthesound/Fizgig"
repo: "shootthesound/Fizgig"
license: "Apache-2.0"
stars: 916
language: "Python"
created: "2026-04-20"
updated: "2026-12-26"
forks: 102
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 73687
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はGPU 16GB以上・RAM 48GB以上を動作要件としているが、READMEはファインチューニングを8GB GPUから可能と説明している。元投稿のモデル融合機能に限定した条件かどうかはREADMEから確認できず、条件の範囲を確定できない。 元投稿にある「Fizgig 9.8.3」のブロック融合・強度調整・新しいベースモデルとしての保存機能、およびGPU 16GB以上・RAM 48GB以上（16GB GPUでは64GB）という条件は、添付READMEから確認できません。READMEはファインチューニングを8GB GPUから可能と記載していますが、対象機能や条件の範囲が異なる可能性があり、元投稿の条件との関係は確定できません。機能の実用性・再現性は未確認です。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mapte_fireball/status/2124343415144116729"]
fetched_at: "2026-12-26T19:13:26.674603+00:00"
---

# Fizgig

## 出来ること

- READMEでは、複数の画像モデルを対象にLoRA学習、ファインチューニング、LoRA修復、学習結果の確認を行うワークベンチとして説明されています。対象モデルの一覧にはKlein 9B、Flux 3 Image Klein、Fibo 2.0、Krea 2、MiniMax H3、Qwen Image 2.1、SDXLなどが記載されています。元投稿にあるモデルブロック融合機能はREADMEで確認できません。

## 目的・背景

- READMEは、コンシューマー向けGPUでのモデル学習・ファインチューニングや、再学習せずにLoRAを修正する用途を掲げています。これらは開発者による説明で、独立した実測結果ではありません。

## 依存関係

- 添付READMEの提示範囲から、具体的な依存パッケージやバージョンは確認できません。

## 実行条件

- READMEはファインチューニングを8GB GPUから可能と説明しています。対象モデルや設定ごとの条件は、提示されたREADME範囲から特定できません。元投稿のGPU 16GB以上・RAM 48GB以上という条件も、このREADMEでは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはInstall節へのリンクを示していますが、添付された本文範囲には具体的なインストール手順が含まれていません。

## 変更履歴

- 2026-12-26: 初回登録
