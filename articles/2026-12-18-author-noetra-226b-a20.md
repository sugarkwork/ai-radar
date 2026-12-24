---
name: "大規模言語モデル（Noetra-226B-A20）の開発：事後学習と生成の高速化"
genre: "article"
url: "https://zenn.dev/noetra_techblog/articles/090c0938ed32b7"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "ベンチマークや最大2.15倍の高速化、RLの安定稼働は記事中の著者報告で、今回独立に再測定していない。実用時の結果はモデル、ハードウェア、負荷、設定に依存する。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/hillbig/status/2133801279940071781"]
fetched_at: "2026-12-24T09:17:00.160520+00:00"
---

# 大規模言語モデル（Noetra-226B-A20）の開発：事後学習と生成の高速化

## テーマ

- Noetra-226Bの事後学習、MoEモデルの学習・推論基盤、およびSpeculative Decodingによる生成高速化について、開発者が採用した構成と評価条件を解説する技術記事。

## 著者の主張

- 著者は、SFTと完全非同期RLを用いて日本語の対話・指示追従とエージェント能力の向上を目指したと説明。RLではIcePopなどの補正や安定化策を組み合わせ、事前検証で1,000ステップ超を安定して動作させたと報告している。RL段階にRollout Routing Replayを導入し、推論側のエキスパート選択を学習側で再現したという。推論ではvLLMの`--tensor-parallel-size`と`--enable-expert-parallel`を使うTP/EP構成を紹介し、Noetra出力向けのTool ParserとReasoning Parserを実装したと述べる。Speculative DecodingではEAGLE-3、DFlash2、DSparkを比較し、著者の評価条件下でDFlash2が入力長1k・同時リクエスト数32で最大2.15倍のスループットを示したとしている。

## 裏取り・注意点

- 記事はNoetra Tech Blog上のNoetra開発戦略室による技術解説で、2026-12-18公開。記載された構成・手順・ベンチマーク値は著者の説明・報告として扱う。速度評価はリリース候補版、vLLM v0.33.0、NVIDIA B200 8枚・TP=8、greedy生成など記事記載の条件に基づく。実機での再現や独立検証は行っていないため、報告値を一般的な性能保証とはみなせない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Noetra開発戦略室「大規模言語モデル(Noetra-226B-A20)の開発：事後学習と生成の高速化」](https://zenn.dev/noetra_techblog/articles/090c0938ed32b7)

## 変更履歴

- 2026-12-24: 初回登録
