---
name: "DeerFlow"
genre: "agent-framework"
url: "https://github.com/bytedance/deer-flow"
repo: "bytedance/deer-flow"
license: "MIT"
stars: 85839
language: "Python"
created: "2025-05-07"
updated: "2026-11-26"
forks: 12116
open_issues: 975
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 111863
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/DivyanshT91162/status/2125833973205270704"]
fetched_at: "2026-11-26T09:19:54.225486+00:00"
---

# DeerFlow

> 出典の確認日時: 2026-11-26 09:19 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEでは、サブエージェントの計画・起動、メモリ、ファイルシステム、スキル、サンドボックス内実行を備えたエージェント実行基盤と説明されている。調査、データパイプライン、スライド作成、ダッシュボード、コンテンツ作業などの用途例も挙げている。これらはREADME記載の機能・用途であり、個別の成果は独立に検証していない。

## 目的・背景

- READMEによると、DeerFlowは当初のDeep Researchフレームワークから、複雑な複数段階の作業に対応する「super agent harness」へと再構築された。2.0は一から書き直され、1.xとはコードを共有しないと記載されている。

## 依存関係

- READMEはLangGraphとLangChainを基盤として挙げている。実行方法に応じてDocker、またはローカル開発用のNode.js 22以上、pnpm、uv、nginxが必要とされる。モデル呼び出しのテストにはモデル認証情報が必要。詳細な構成はREADMEが案内するConfigurationおよびDeploymentガイドを参照。

## 実行条件

- README記載の前提はPython 3.12以上、Node.js 22以上。導入はリポジトリをcloneしてmake setupを実行し、Docker利用時はmake docker-init、make docker-startを実行する。ローカル開発時はmake check、make install、make devの順。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- git clone https://github.com/bytedance/deer-flow.git\ncd deer-flow\nmake setup\nmake docker-init\nmake docker-start\n\nローカル開発ではDockerコマンドの代わりにmake check、make install、make devを使用する。モデル呼び出しを試す前にモデル認証情報を設定し、make doctorで設定を確認する。

## 変更履歴

- 2026-12-05: 初回登録
