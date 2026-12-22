---
name: "AgentSafeEvo: Adversarial Co-Evolution for LLM Agent Safety"
genre: "article"
url: "https://arxiv.org/abs/2610.19422"
published: "2026-10-14"
flags: ["unverified"]
risk_notes: "unverified。論文の手法・実験結果は著者らの報告であり、こちらでは再実行・独立検証していない。実用性と再現性は未確認。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/rS_alonewolf/status/2134177913541173340"]
fetched_at: "2026-12-22T12:03:48.933952+00:00"
---

# AgentSafeEvo: Adversarial Co-Evolution for LLM Agent Safety

## テーマ

- LLMエージェントが複数ターンのツール利用中に受ける攻撃への防御を、攻撃者と防御者の共進化で学習する研究。

## 著者の主張

- 著者らは、攻撃者がユーザー要求・ツール定義・環境観察を含む敵対的タスクを生成し、防御者が安全に正当なタスクを完了する枠組みを提案している。防御者報酬のタスク内変動を使う学習可能性に基づく重み付けを導入し、攻撃者と防御者の更新に反映する。論文は複数の安全性・一般能力ベンチマークで堅牢性とタスク性能が改善したと報告するが、これは著者らの実験結果である。

## 裏取り・注意点

- 論文本文には、攻撃者の初期化と共同敵対学習の方法、データ構成、評価内容の記述がある。著者らが関連資料として示す公式リポジトリのREADMEにも手法と実行手順が掲載されている。READMEは論文の手法を実行する際の追加資料であり、本記事の対象は論文。実機での再実行や独立した性能検証はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文・公開日: https://arxiv.org/abs/2610.19422
公式リポジトリREADME（関連資料）: https://github.com/lalalamdbf/AgentSafeEvo

## 変更履歴

- 2026-12-22: 初回登録
