---
name: "Run long horizon tasks with Codex"
genre: "coding-agent"
url: "https://developers.openai.com/blog/run-long-horizon-tasks-with-codex"
published: "2026-02-23"
author: "Derrick Choi"
flags: ["unverified"]
risk_notes: "著者による実験報告。約25時間の実行結果や品質は独立検証されておらず、実用性・再現性は未確認。本番運用の実績としては扱えない。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/RealMarvelX/status/2133906374501294420"]
fetched_at: "2026-12-23T12:24:38.065775+00:00"
---

# Run long horizon tasks with Codex

## テーマ

- Codexで長時間の開発を進めるため、仕様・計画・実行手順・進捗をMarkdownに保存し、マイルストーンごとに検証する方法。

## 著者の主張

- 著者は空のリポジトリからデザインツールを作る実験にGPT-5.3-CodexのExtra Highを使用し、約25時間、約1300万トークンで約3万行のコードを生成したと報告する。Prompt.mdに目標・対象外・制約・成果物・完了条件を定義し、Plan.mdで検証可能なマイルストーンに分割する。Implement.mdで計画に沿った変更、各段階の検証と失敗時の修正を指示し、Documentation.mdに進捗・判断理由・実行方法・既知の問題を記録する。

## 裏取り・注意点

- 公式記事で著者、公開日、4ファイルの役割と検証手順を確認した。著者はテスト、lint、型チェックなどを実施したと述べ、実験を本番運用とは区別している。実行時間や成果物の品質は著者の報告であり、独立実測や再現性の確認は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Derrick Choi, Run long horizon tasks with Codex, OpenAI Developers, 2026-02-23。https://developers.openai.com/blog/run-long-horizon-tasks-with-codex

## 変更履歴

- 2026-12-23: 初回登録
