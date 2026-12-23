---
name: "From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses"
genre: "article"
url: "https://arxiv.org/html/2612.33053v1"
published: "2026-12-20"
flags: ["unverified"]
risk_notes: "論文の著者らによるベンチマーク報告。3回の実行だけでは統計的有意性を示さず、本番環境での安全性も確立していない。実際の運用効果・再現性は未確認。著者らは本番導入前にサンドボックス評価と人による確認を推奨している。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/itarutomy/status/2135514470910992704"]
fetched_at: "2026-12-23T04:03:16.552813+00:00"
---

# From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses

## テーマ

- 失敗の実行証拠とハーネスの具体的な変更の間に、望ましい行動・適用場面・境界条件・根拠となる証拠を記した「行動ルーブリック」を置き、モデルの重みを更新せずにエージェント・ハーネスを進化させる手法RHEを扱う。

## 著者の主張

- 著者らは、各ラウンドで実行軌跡から行動上の問題を診断してルーブリックを作り、階層型経験メモリから類似ルーブリックと関連証拠・過去の実装を検索すると説明する。構造編集（ツールやミドルウェア等）とガイダンス編集（プロンプトや記憶等）は同じ親ハーネスから候補を作り、両方の変更が互換なら統合候補も作成する。候補をheld-inタスクで評価し、改善したものを次ラウンドの親として最大10ラウンド進める。

論文の総合成功率表では、RHEが比較した各条件で最高だったと報告されている。例としてSWE-bench VerifiedのOverallはGPT-5で初期61.40%から68.67%、GLM-5で72.13%から76.73%、MiniMax-M2.5で73.20%から75.80%。AppWorldではGLM-5が75.00%から92.22%。これらは著者らの実験結果であり、独立に確認された効果ではない。

## 裏取り・注意点

- 一次資料はarXivの論文ページ。本文記載ではSWE-bench Verifiedの500タスクをheld-in 150件・held-out 350件に、AppWorldの180タスクを90件ずつに分け、held-outを更新・選択に使わず評価している。論文は各条件の評価手順やプロンプト付録を記載している。

著者らは、主な比較スコアが固定済みハーネスの評価3回を要約した値であること、アブレーションと転移の一部は独立した進化3回の要約であることを区別している。また「3回だけでは統計的有意性を確立しない」と明記。進化したハーネスは意図しない挙動を導入し得て、本番安全性は実験で確立されていないとしている。論文中の性能値・再現性・実運用への適用可能性は独立検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Fang et al., “From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses,” arXiv:2612.33053v1. https://arxiv.org/html/2612.33053v1

## 変更履歴

- 2026-12-23: 初回登録
