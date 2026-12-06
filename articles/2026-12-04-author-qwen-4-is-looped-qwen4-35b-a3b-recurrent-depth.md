---
name: "Qwen 4 Is Looped! — Qwen4-35B-A3Bのrecurrent-depth手法と利用手順"
genre: "article"
url: "https://blog.tiltastech.com/projects/looped-qwen4-35b-recurrent-depth/"
published: "2026-12-04"
flags: ["unverified"]
risk_notes: "性能値・ベンチマーク結果・記事中の手順は著者の報告であり、独立した再現や実機動作は未確認。記事によればsushi v1.9.1ではvLLMベンチマークと同じ完全なv4 delta_rms_matchの再現にはならず、その対応はmlx/default_t3側とされる。"
type: "article"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/NFT_Chen/status/2129501679947239709"]
fetched_at: "2026-12-06T19:38:15.111448+00:00"
---

# Qwen 4 Is Looped! — Qwen4-35B-A3Bのrecurrent-depth手法と利用手順

## テーマ

- Qwen4-35B-A3Bの中間16層（L12..27）を複数回実行するrecurrent-depth手法と、sushiまたはvLLMで利用する手順を紹介する作者本人の記事。

## 著者の主張

- 著者は、22.8 MBのアダプターで基盤モデルの重みを変更せず中間層をループさせ、LiveCodeBench v6が48.3%から66.7%、AIME 2024が86.7%から93.3%になったなど、8ベンチマーク・681問での結果を報告している。これらは著者が記事で提示した評価値で、独立測定済みの結果ではない。

## 裏取り・注意点

- 記事掲載のApple Silicon向け手順は、Hugging Faceからsushi用T=3 sidecarを取得し、対応するQwen4-35B-A3B Cooler pack（STQまたはBF16）をsushi serveで起動するもの。NVIDIA向けはvLLMプラグインをインストールし、記事記載の環境変数・vllm serve設定で起動する。必要条件として記事は、vLLMのqwen4_moe対応（例としてvllm 0.19.1rc1以降）、FP8設定、Engram CPU offload等を挙げる。記事はsushi v1.9.1の実装差も明記し、vLLMベンチマークで使われた完全なv4 delta_rms_matchはmlx/default_t3にあるとしている。jasontitus/loopedqwenのREADMEはQwen3.8-27Bを主題としつつQwen4向けプレイブックやプラグインへの案内を含むが、READMEの一般説明だけでは記事の個別ベンチマークや手順の実動作を独立確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 作者本人の記事（公開日 2026-12-04）: https://blog.tiltastech.com/projects/looped-qwen4-35b-recurrent-depth/

## 変更履歴

- 2026-12-06: 初回登録
