---
name: "Cooked Data, Clean Report: Language Models Vouch for Fabricated Research Results"
genre: "article"
url: "https://arxiv.org/abs/2612.49090"
published: "2026-12-30"
flags: ["unverified"]
risk_notes: "結果は論文で構成した研究結果表ベンチマークと、実験時に用いたモデル・設定に関するもの。一般の研究データ全般に対する検出能力を示すものではない。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/rS_alonewolf/status/2139049261623021780"]
fetched_at: "2027-01-02T02:24:39.025951+00:00"
---

# Cooked Data, Clean Report: Language Models Vouch for Fabricated Research Results

## テーマ

- 研究結果表に含まれる捏造を、LLMがどの程度見つけられるかを調べた論文。算術的な矛盾と、各数値は成立し得る一方で表全体に不自然な規則性があるケースを分けて評価している。

## 著者の主張

- 著者は、14モデルに捏造された表240件と真正な表120件を評価させた。通常の質問では、算術的な矛盾を含む項目の検出率は全モデル平均70.8%、独立実験の表として不自然な数値パターンの検出率は5.4%。チェックリストで確認項目を示した条件では、後者は25.4%になったと報告している。著者は、LLMの「問題を見つけなかった」という報告だけではデータが真正だとは確認できないと論じている。

## 裏取り・注意点

- arXiv掲載の論文本文で、対象が研究結果表であること、評価方法、モデル数、検出率を確認。論文は、捏造表240件と真正な表120件を用い、14モデルに通常の質問とチェックリスト条件で回答させたとしている。これは著者による実験報告であり、本確認では独立再現や実用上の有効性を検証していない。ベンチマークは表中に仕込んだ既知の算術的矛盾や数値パターンを対象としており、研究不正全般の判定性能を示すものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Zhen Yang, “Cooked Data, Clean Report: Language Models Vouch for Fabricated Research Results,” arXiv:2612.49090v1. 論文要旨・本文および提出日を確認。

## 変更履歴

- 2027-01-02: 初回登録
