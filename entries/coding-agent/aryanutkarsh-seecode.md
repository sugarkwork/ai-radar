---
name: "SeeCode"
genre: "coding-agent"
url: "https://github.com/Aryanutkarsh/SeeCode"
repo: "Aryanutkarsh/SeeCode"
stars: 1299
forks: 106
open_issues: 2
size_kb: 22735
language: "JavaScript"
created: "2026-10-02"
updated: "2026-11-24"
archived: false
license: "MIT"
commits_30d: 5
commits_90d: 62
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2123121561360056716"]
fetched_at: "2026-12-24T07:00:14.124051+00:00"
---

# SeeCode

## 出来ること

- 短い仕様から、操作可能なアニメーション図を生成し、単一のHTMLファイルとして利用できます。READMEでは45種類の図に対応すると説明されています。Mermaidのインポート、静的図、SVG・PNG・GIF・MP4への出力にも対応すると記載されています。

## 目的・背景

- 図をHTMLで開いて共有でき、接続の追跡、コンポーネントへのフォーカス、経路の段階表示などを行えるツールとして紹介されています。これらはREADMEに記された機能説明で、独立した実機検証ではありません。

## 依存関係

- READMEのバッジには依存関係0と記載されています。

## 実行条件

- READMEにはClaude Code向けのプラグイン導入方法と、Cursor・Codex・OpenCodeなどのAgent Skillsホスト向け導入方法が掲載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Agent Skillsホストでは `npx skills add Aryanutkarsh/seecode -g` を実行して導入し、「Use SeeCode to show how checkout works: the browser calls the API, the API writes to Postgres, charges Stripe and publishes an event to Kafka.」のように作りたい図を依頼します。以後も自然言語で強調箇所やテーマ、出力形式を指示できるとREADMEに記載されています。

## 変更履歴

- 2026-12-24: 初回登録
