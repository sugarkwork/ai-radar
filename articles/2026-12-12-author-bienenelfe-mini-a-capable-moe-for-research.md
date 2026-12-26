---
name: "Bienenelfe-Mini: A Capable MoE for Research"
genre: "article"
url: "https://aleph-alpha.com/en/blog/bienenelfe-mini/"
published: "2026-12-12"
flags: ["unverified"]
risk_notes: "性能比較とベンチマーク値は記事内でAleph Alphaが報告した結果で、独立実測ではない。記事は本番利用を想定しないと明記している。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Romka2x/status/2132251379049566363"]
fetched_at: "2026-12-26T22:24:40.578412+00:00"
---

# Bienenelfe-Mini: A Capable MoE for Research

## テーマ

- 研究・実験向け小型MoE言語モデル Bienenelfe-Mini の構成、学習段階別チェックポイント、比較評価、利用開始方法を紹介するAleph Alpha公式記事。

## 著者の主張

- Aleph Alphaは、Bienenelfe-Miniを英語・ドイツ語向け、総パラメータ11.9B・トークンあたり有効パラメータ0.65BのMoEモデルと説明する。Base、SFT、RL後など複数段階のチェックポイントを公開し、研究者が追加学習や段階比較に使えるとしている。記事記載の起動例は `pip install "aleph-alpha-inference>=3"` と vLLM の `vllm serve Aleph-Alpha/Bienenelfe-Mini --kv-cache-dtype fp8 --reasoning-parser bienenelfe1 --tool-call-parser bienenelfe1 --enable-auto-tool-choice`。FP8非対応GPU向けのBF16 revision指定、llama.cppのGGUF起動例、transformersでのロード例、推奨 sampling parameters（temperature=1.0、top_p=0.99、top_k=128）も掲載している。記事によれば重みはApache 2.0条件で提供される。

## 裏取り・注意点

- 記事そのものに具体的な利用手順と設定があるため、記事を手順の出典として登録。モデルの実機動作は独立検証していない。ベンチマーク比較は著者側の評価であり、記事は評価ハーネスや集計方法の説明と、公開論文間でOverall値を直接比較できない旨も記載している。記事はBienenelfe-Miniを本番用途向けとしていない。

対応言語: Aleph AlphaはBienenelfe-Miniを英語・ドイツ語向けとして説明。記事ではBaseモデルの比較評価を英語・ドイツ語で掲載し、post-trainedモデルについても英語・ドイツ語の能力を記載。（出典: https://aleph-alpha.com/en/blog/bienenelfe-mini/）
日本語対応: 日本語対応について記事に明記なし。不明。（出典: https://aleph-alpha.com/en/blog/bienenelfe-mini/）

## 出典

- Aleph Alpha公式記事。記事内の「Get started」にvLLM、llama.cpp、transformersの利用例と推奨サンプリング設定を掲載。

## 変更履歴

- 2026-12-26: 初回登録
