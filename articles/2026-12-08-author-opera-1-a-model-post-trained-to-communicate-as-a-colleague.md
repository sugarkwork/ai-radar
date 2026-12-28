---
name: "Opera-1: A Model Post-Trained to Communicate as a Colleague"
genre: "article"
url: "https://concept.dev/blog/opera-1"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "結果はConcept社内のSlack質問165件と同社チームの選好評価に基づく著者報告。別組織での再現性や一般化は独立確認されていない。記事の手法・結果は未検証（unverified）。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/NFT_Chen/status/2130582064332505490"]
fetched_at: "2026-12-28T18:00:55.947354+00:00"
---

# Opera-1: A Model Post-Trained to Communicate as a Colleague

## テーマ

- Conceptの社内Slack履歴とチームの選好を使い、モデルを「同僚らしい」社内コミュニケーション向けに後学習する方法。

## 著者の主張

- 著者は、10か月分のSlack履歴から376問のベンチマーク（学習186、検証25、テスト165）を作成し、チーム投票に調整したLLM judgeを報酬として3つのオープンウェイトモデルを後学習したと説明する。学習にはTinkerとLoops、rank-32 LoRAを使い、学習ごとに8件の候補文を生成して比較評価する手順を記載。著者報告では3モデルすべてが約200 Elo向上し、後学習したKimi K3.1 ProとInkling 2 Smallはテストセット上で評価対象の全APIモデルを上回った。これは記事内の評価結果であり、独立実測ではない。

## 裏取り・注意点

- 手順の出典はConcept公式記事そのもの。記事によれば、人間評価はConceptチームによる401組のブラインド比較、学習済みjudgeの人間投票との一致率は保留ペアで72%。テストはConceptのSlack由来165問で、著者自身も他社への一般化を見込みとして述べている。したがって報告された性能や一般化可能性は独立に確認されておらず、実用・再現性も未確認（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Concept公式技術記事「Opera-1: A Model Post-Trained to Communicate as a Colleague」https://concept.dev/blog/opera-1

## 変更履歴

- 2026-12-28: 初回登録
