---
name: "Windmill"
genre: "other"
url: "https://github.com/windmill-labs/windmill"
repo: "windmill-labs/windmill"
license: "unknown"
stars: 19240
language: "Rust"
created: "2022-05-05"
updated: "2026-12-24"
forks: 1214
open_issues: 891
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 602721
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2136116185339249037"]
fetched_at: "2026-12-24T15:37:13.054794+00:00"
---

# Windmill

## 出来ること

- Python、TypeScript、Go、Bashなどで書いたスクリプトを、共有可能なUI、API、cronジョブとして利用できます。スクリプトを組み合わせてフロー、データパイプライン、AIエージェントを作成でき、ReactやSvelteによるアプリにも構成できます。実行の起点としてスケジュール、Webhook、HTTPルート、Kafka、WebSocket、メールなどがREADMEに挙げられています。

## 目的・背景

- コードを中心にワークフロー、アプリ、AIエージェントを構築・運用するオープンソースのセルフホスト可能なプラットフォームです。READMEは、スクリプトを既存のコード資産からフローやアプリへ構成し、レビューや環境間の昇格を通じて運用する仕組みを説明しています。

## 依存関係

- READMEには、TypeScriptの例で`windmill-client`と`dayjs`を使用し、npmパッケージを自動で解決・固定すると記載されています。全機能に共通する依存関係の一覧はREADME抜粋にありません。

## 実行条件

- READMEはセルフホスト方法としてDocker Compose、Kubernetes（Helm charts）、クラウドプロバイダーを案内しています。具体的な構成要件や各方式の必要リソースは、このREADMEの記載範囲では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの基本例では、Web IDEまたはGit同期でPython、TypeScript、Go、Bashなどのスクリプトを定義します。型付き引数からフォームが生成され、スクリプトをフローエディターで連結するかYAMLで構成できます。その後、複雑なUIを追加したり、スケジュールやWebhookなどのトリガーを設定したりできます。

## 変更履歴

- 2026-12-24: 初回登録
