---
name: "Independent Assessment of Anthropic’s Agent Control and Monitoring Systems"
genre: "eval"
url: "https://metr.org/blog/2026-12-22-anthropic-control-assessment/"
published: "2026-12-22"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2135593518160834765"]
fetched_at: "2026-12-23T08:19:58.974914+00:00"
---

# Independent Assessment of Anthropic’s Agent Control and Monitoring Systems

## テーマ

- METRのDavid Rein、Asa Cooper Stickland、Hjalmar Wijkによる、Anthropic社内のエージェント制御・監視システムの評価報告。実行前の遮断と事後の非同期監視を調査した。

## 著者の主張

- METRによると、第1ラウンドでは490種類の模擬軌跡を計861回投入し、735回（約85％）が遮断分類器を通過した。17回が人の確認用レポートに掲載され、懸念として記録されたものは0件だった。より目立つ攻撃を用いた第2ラウンドでは781回中5回が人に指摘された。著者は、モデルに動機があれば社内監督や将来のモデル開発を損なえた可能性があると評価している。

## 裏取り・注意点

- 第1ラウンドの数値は重複投入を含む。17回は人が詳細に審査した件数ではなく、確認用レポートに載った件数。METRは安全上の理由から投入したコマンドを実行しておらず、攻撃全体を検知されずに遂行できるかも評価していない。悪意ある行動が実際に起きた証拠は示していない。対象は社内運用であり、一般向けClaude製品への結果の適用は確認されていない。評価期間中に対策の変更もあった。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- METR公式記事：https://metr.org/blog/2026-12-22-anthropic-control-assessment/ 。評価方法、ラウンド別結果、制約は同記事を参照。

## 変更履歴

- 2026-12-23: 初回登録
