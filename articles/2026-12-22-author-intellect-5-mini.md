---
name: "INTELLECT-5-mini：自动化预训练研究"
genre: "article"
url: "https://www.primeintellect.ai/pretraining"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "主要な学習規模・goodput・性能比較はPrime Intellectによる報告で、この記事だけでは独立に検証されていない。約83倍は記事中の推定比較値であり、学習条件や評価方法、計算量推定に依存する。記事はモデルと詳細技術報告を今後共有する予定としている。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/NFT_Chen/status/2135473187899211991"]
fetched_at: "2026-12-23T06:04:52.239198+00:00"
---

# INTELLECT-5-mini：自动化预训练研究

## テーマ

- Prime IntellectがINTELLECT-5-miniの事前学習と、研究・クラスタ運用におけるAIエージェント活用を報告した技術記事。

## 著者の主張

- Prime Intellectは、87B総パラメータ・3.6BアクティブのMoEモデルを、1,024基のH100で5.5兆トークン、5.5日間学習したと報告。エージェントがカスタムGPUカーネルの大半を書いて最適化し、学習中はインフラ側への人手介入なしで運用エージェントが監視・異常調査・障害復旧を調整したとしている。goodputは91.6%。コード評価でDeepSeek-V4 Proに対する計算量倍率は、同社の推定で予測値82.9倍、EMAの観測比較値88.1倍。

## 裏取り・注意点

- 規模、エージェントの役割、goodputおよび評価値は記事の著者であるPrime Intellectの報告として扱う。記事はUncheatableEvalで82チェックポイントと他の27モデルを比較したと説明し、事前学習FLOPsを「6 × active_parameters × training_tokens」と推定。トークン数が非公開のモデルには仮定を置くほか、トークン/パラメータ比や評価データ、学習データとの重なりなどによる制約も説明している。従って倍率は実測された一般的な効率保証ではなく、同社の比較・推定結果。独立再現はこの記事で確認されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Prime Intellect公式記事「INTELLECT-5-mini: Automating Pretraining Research」。記事に示された公開日：2026-12-22。

## 変更履歴

- 2026-12-23: 初回登録
