---
name: "Remocn"
genre: "video-gen"
url: "https://github.com/Remocn/remocn"
flags: ["unverified"]
risk_notes: "Remotionには別途ライセンスが適用され、企業によってはライセンスが必要とREADMEに記載されている。具体的な適用条件は添付資料では確認できない。"
repo: "Remocn/remocn"
stars: 2378
forks: 155
open_issues: 13
size_kb: 67404
language: "TypeScript"
created: "2026-04-07"
updated: "2026-12-29"
archived: false
license: "MIT"
commits_30d: 59
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/RoundtableSpace/status/2125767746881486920"]
fetched_at: "2026-12-30T01:26:32.017461+00:00"
---

# Remocn

## 出来ること

- READMEによると、動画の要件から絵コンテを計画し、Remotionコンポーネントを導入して動画を組み立てる。Claude Codeプラグインには、静止画を使って文字の切れや低コントラストなどを確認するワークフローも含まれる。ホスト型MCPはコンポーネント検索、ドキュメント取得、動画計画、プレビューを提供するが、動画のレンダリングは行わない。

## 目的・背景

- 製品デモや告知動画などの制作で、用意されたコンポーネントとデザイン上のルールをエージェントが使えるようにするプロジェクト。READMEでは935個のMITライセンスのRemotionコンポーネントを提供すると説明している。

## 依存関係

- Remotionが前提。エージェントはshadcn CLIで選択したコンポーネントをプロジェクトに導入する。

## 実行条件

- READMEはClaude Code、Codex、Cursor、GitHub Copilotのほか、スキルを読み込める、またはMCPに接続できるエージェントを対象としている。ホスト型MCPはStreamable HTTPを使用し、READMEによればAPIキーとアカウントは不要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeでは `/plugin install remocn --marketplace Remocn/remocn` でプラグインを導入し、`/remocn:video` に動画の要件を続けて指定する。READMEによると、絵コンテの段階で一度停止し、方向性を変更できる。完成後は `npx remotion render <slug>` でレンダリングする。

## 変更履歴

- 2026-12-30: 初回登録
