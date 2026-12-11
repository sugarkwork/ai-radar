---
name: "Building with Jev"
genre: "coding-agent"
url: "https://github.com/dbreunig/building-with-jev-skill"
repo: "dbreunig/building-with-jev-skill"
license: "unknown"
stars: 171
language: "unknown"
created: "2026-09-17"
updated: "2026-10-29"
forks: 12
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 15
archived: false
flags: ["unverified"]
risk_notes: "ライセンスは確認できていない。READMEでは画像およびBox形式の質問をTypeSafe API上の実験的機能としている。実用性・再現性は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/GitTrend0x/status/2121234250112389441"]
fetched_at: "2026-12-11T13:21:03.395542+00:00"
---

# Building with Jev

## 出来ること

- Jevを呼び出すプログラムのためのエージェントスキル。Choice、Score、Noul、Box形式の質問設計、画像を含む状態構造、コード内での回答の組み立て、信頼度しきい値、誤答や低信頼度となる質問の診断を扱う。対象はjev-1.14およびjev-1.13。READMEは画像とBox形式の質問をTypeSafe APIの実験的機能として説明している。

## 目的・背景

- TypeSafeの公式スキルがAPIと利用箇所の案内を扱うのに対し、このスキルは質問の作成、回答の構成、失敗する質問の修正に焦点を当てる。

## 依存関係

- READMEでは、Claude Codeプラグイン、Skills CLI、または手動コピーによる導入方法を案内している。個別の実行時依存関係はREADMEに記載されていない。

## 実行条件

- README記載の対象モデル版はjev-1.14およびjev-1.13。利用にはClaude Codeプラグイン、Skills CLI対応エージェント、またはスキルフォルダーを配置できるエージェント環境が必要。個々の環境要件の詳細は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeでは、次のコマンドを実行してプラグインを追加し、インストールする。

```text
/plugin marketplace add dbreunig/building-with-jev-skill
/plugin install jev@building-with-jev
```

Skills CLIを使う場合は `npx skills add dbreunig/building-with-jev-skill` を実行する。手動導入ではリポジトリをcloneし、`skills/jev` を個人用スキルディレクトリへコピーする。READMEによると、ClaudeはJevまたはTypeSafeの質問に関するタスクでスキルを自動ロードし、`/jev` でも呼び出せる。実用性・再現性は未確認。

## 変更履歴

- 2026-12-11: 初回登録
