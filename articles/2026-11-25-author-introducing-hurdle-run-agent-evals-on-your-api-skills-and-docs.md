---
name: "Introducing Hurdle: Run agent evals on your API, skills, and docs"
genre: "eval"
url: "https://www.together.ai/blog/introducing-hurdle-run-agent-evals-on-your-api-skills-and-docs"
published: "2026-11-25"
flags: ["unverified"]
risk_notes: "機能・手順はTogether AIの記事の説明に基づく。ここでは実機での動作や再現性を独立確認していない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/stretchcloud/status/2136063337045836164"]
fetched_at: "2026-12-24T20:15:14.630833+00:00"
---

# Introducing Hurdle: Run agent evals on your API, skills, and docs

## テーマ

- Together AIのHurdleを使い、コーディングエージェントが自社のAPI、skill、ドキュメントを使って実タスクを遂行できるか評価する方法。

## 著者の主張

- Together AIはHurdleをオープンソースのnpmライブラリと説明し、タスクごとにコードチェック、操作を止めるguard、記録セッションを評価するLLM judgeを組み合わせられるとしている。モデルや実行条件ごとの合格率を比較し、繰り返し実行できる。記事にはGPUクラスタを誤って作成しないようPOST要求をguardで遮断する例、suite定義、`npx hurdle run --view`による実行例がある。ローカル実行とTogether Sandboxを使う実行の違いや、Node.js 22.18以降などの開始条件も記載されている。

## 裏取り・注意点

- 記事はTogether AIによる一次資料であり、記載された設定・手順と機能説明を確認した。Hurdleの挙動や記事中の結果は独立に実行・検証していない。ローカル実行ではエージェントが利用者権限で動き、sandboxed runではGuardianがAPI要求を監視・制御すると記事は説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Together AI: Introducing Hurdle](https://www.together.ai/blog/introducing-hurdle-run-agent-evals-on-your-api-skills-and-docs)

## 変更履歴

- 2026-12-24: 初回登録
