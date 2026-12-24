---
name: "Less Precision, Less Forgetting: How Weight Precision Shapes Skill Retention During LLM Fine-Tuning"
genre: "article"
url: "https://arxiv.org/abs/2612.39602"
published: "2026-12-23"
flags: ["unverified"]
risk_notes: "記載された数値と結論は著者らの論文内の実験報告であり、独立した再現確認はしていない。arXivページには査読状況の記載がない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/arnaudmercier/status/2136144714000699880"]
fetched_at: "2026-12-24T18:14:59.857402+00:00"
---

# Less Precision, Less Forgetting: How Weight Precision Shapes Skill Retention During LLM Fine-Tuning

## テーマ

- LLMのファインチューニングで新しい能力を学習する際に、既存能力をどの程度保持できるかと、重み・勾配・optimizer stateの保存精度との関係を調べた論文。

## 著者の主張

- 著者らは、計算精度を同じにして保存精度をfloat32からbfloat16へ変えると、検証したfull SFT設定で忘却が一貫して減り、平均で最大16.3ポイントの差があったと報告している。また、保存精度の影響がファインチューニング手法の選択より大きくなる場合や、新タスク精度の優劣が逆転する場合があり、学習率も保存精度と合わせて調整すべきだと述べる。これらは論文の実験条件内での著者報告である。

## 裏取り・注意点

- arXivの一次資料でタイトル、著者、要旨、投稿日を確認した。論文ページには28ページ・10図とあり、独立した再現確認は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv:2612.39602](https://arxiv.org/abs/2612.39602)

## 変更履歴

- 2026-12-24: 初回登録
