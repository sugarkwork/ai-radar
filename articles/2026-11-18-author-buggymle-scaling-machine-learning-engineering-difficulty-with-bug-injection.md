---
name: "BuggyMLE: Scaling Machine Learning Engineering Difficulty with Bug Injection"
genre: "eval"
url: "https://arxiv.org/abs/2611.25088"
published: "2026-11-18"
flags: ["unverified"]
risk_notes: "記載されたベンチマーク結果と転移性能は論文著者らの評価報告で、独立に再現・検証した結果ではありません。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2124684379024773607"]
fetched_at: "2026-12-27T07:45:54.204629+00:00"
---

# BuggyMLE: Scaling Machine Learning Engineering Difficulty with Bug Injection

## テーマ

- MLエンジニアリング向けのリポジトリ単位ベンチマークと、制御されたバグ注入による課題難易度のスケーリング。

## 著者の主張

- 著者らは、リポジトリ規模・依存関係・パッチサイズなど10の構造的特徴からなるCode Complexity Index（CCI）を提案し、8つの公開コーディングベンチマークの平均解答率との関係をR²=0.951と報告している。また、222のソースリポジトリを基に6,600超のバグ注入済みバリアントを作成し、14モデルで難易度を最も易しい層から最も難しい層へ上げると最高解答率が95%から9%に低下したと報告。さらに、200の追加MLリポジトリによるカリキュラムで微調整したQwen3.5-9Bについて、SWE-bench Liteの解決率が24%から33%に上がったと記載している。これらは論文内での著者らの実験報告。

## 裏取り・注意点

- arXivの論文要旨と投稿情報でタイトル、著者、2026-11-18の提出日を確認。要旨はCCI、BuggyMLE、評価モデル数と報告値を記載している。数値の独立再現や実運用での効果は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2611.25088

## 変更履歴

- 2026-12-27: 初回登録
