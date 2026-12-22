---
name: "Nemotron Cascade-3 scores 75.7 on SWE Verified with 3B active parameters"
genre: "article"
url: "https://hol.org/blog/nvidia-nemotron-cascade-3"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "ベンチマーク値とハードウェア情報はNVIDIAの公表資料に基づくもので、独立した再現結果は確認できていない。記事中の実行手順についても、ここでは動作を確認していない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/fatpeng/status/2135265085052404114"]
fetched_at: "2026-12-22T07:07:37.005317+00:00"
---

# Nemotron Cascade-3 scores 75.7 on SWE Verified with 3B active parameters

## テーマ

- NVIDIAのNemotron-Labs Cascade-3-30B-A3Bモデルについて、公開ベンチマーク、モデル構成、必要なハードウェア、エージェント用途を紹介する記事。

## 著者の主張

- HOLは、Cascade-3がコーディングやターミナル操作を含むエージェント用途向けのモデルであり、一般用途では専門モデルとして評価すべきだと論じている。記事はSWE-bench Verifiedで75.7%、Terminal-Bench 2.1で85.3%、HLE（ツールなし）で15.4%という値を紹介し、SWE-bench Verifiedでは比較対象に上回られているモデルもあると指摘する。これらはHOLの評価・解釈であり、独立実測値ではない。

## 裏取り・注意点

- NVIDIAの公式モデルカードには、約30BのMoEモデル、約3Bの活性化パラメータ、52層（Mamba 23、MoE 23、attention 6）、コンテキスト上限1,048,576トークンと記載されている。評価表にはSWE Verified 75.7、Terminal Bench 2.1 85.3、HLE（no tool）15.4が掲載され、評価設定としてSWEにmini-swe-agent 2.1.0、terminal評価にmini-swe-agent 2.4.6およびClaude Code 2.1.332を使用したとある。記事が掲載する単一GPUのH100等での実行可否や約63GBのBF16重み容量も、公式カードの記述に基づく。公式カードにはvLLMのセットアップ例があり、vLLM 0.25.1以上、Hugging Face CLI、GPUを1基指定する起動コマンドなどが示されている。実用・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- HOL記事: https://hol.org/blog/nvidia-nemotron-cascade-3
NVIDIA公式モデルカード: https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B

## 変更履歴

- 2026-12-22: 初回登録
