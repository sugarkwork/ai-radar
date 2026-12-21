---
name: "Eigent"
genre: "agent-framework"
url: "https://github.com/eigent-ai/eigent"
repo: "eigent-ai/eigent"
license: "Apache-2.0"
stars: 16045
language: "TypeScript"
created: "2025-07-29"
updated: "2026-12-21"
forks: 1895
open_issues: 267
commits_30d: 39
commit_cadence: "daily"
commits_90d: 100
size_kb: 180033
archived: false
flags: ["unverified"]
risk_notes: "READMEはローカルデプロイを「完全にクラウドから分離」「外部依存なし」と説明していますが、添付されたREADMEだけでは依存関係や通信条件の詳細を確認できません。ローカルモデル統合の条件も、参照先のデプロイガイド未確認のため不明です。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/hsianghui/status/2134845258269937947"]
fetched_at: "2026-12-21T05:41:38.458072+00:00"
---

# Eigent

## 出来ること

- 公式READMEによると、単一エージェントで調査、ファイル編集、コードのデバッグを行い、Multi-Agent Workforceでは作業を複数エージェントに分担して結果をまとめられます。READMEは、クラウドモデル、利用者自身のAPIキー、ローカルモデルを選択できること、MCP・Skill連携、ブラウザー・ターミナルツールキットを掲げています。

## 目的・背景

- READMEは、AIワークスペースを自分で構築・運用できるオープンソースソフトウェアとして紹介しています。ローカルデプロイを推奨方法とし、クラウド接続のクイックスタートも案内しています。

## 依存関係

- クラウド接続クイックスタートではNode.js 18〜22とnpmが前提です。READMEは依存関係の更新時に、プロジェクトルートでnpm install、backendディレクトリでuv syncを実行する手順を示しています。ローカルデプロイの完全な依存関係は参照先ガイドに記載されているため、ここでは確認できていません。

## 実行条件

- クラウド接続モードはアカウント登録が必要とREADMEに記載されています。ローカルデプロイについては、クラウドアカウント不要と説明されています。利用可能なモデルや実際の隔離・通信条件の詳細は、添付READMEだけでは確認できていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- クラウド接続のクイックスタートは、Node.js 18〜22とnpmを用意し、次を実行します。

```bash
git clone https://github.com/eigent-ai/eigent.git
cd eigent
npm install
npm run dev
```

このモードはEigentのクラウドサービスに接続し、アカウント登録を要するとREADMEに記載されています。ローカルデプロイには別のガイドが案内されています。

## 変更履歴

- 2026-12-21: 初回登録
