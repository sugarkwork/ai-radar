---
name: "AutoGPT"
genre: "agent-framework"
url: "https://github.com/Significant-Gravitas/AutoGPT"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEは途中で切れており、AutoGPT Classicの保守状況は確認できない。ホスト版の料金額・試用条件、セルフホストに必要な詳細要件、日本語対応は添付資料では不明。READMEは混合ライセンスを示す一方、取得済みGitHub APIのライセンス値はunknown。各コンポーネントの適用条件は利用前に確認が必要。 GitHub APIでライセンスを確認できていません。"
repo: "Significant-Gravitas/AutoGPT"
stars: 188817
forks: 45749
open_issues: 760
size_kb: 773449
language: "Python"
created: "2023-03-16"
updated: "2026-12-29"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/KOF97AI/status/2137867473924018200"]
fetched_at: "2026-12-29T13:45:53.194708+00:00"
---

# AutoGPT

## 出来ること

- READMEによると、Ottoが専門役割を持つエージェントへの仕事の割り振りを調整する。既存の専門役割を選ぶか独自に作成でき、指示、コンテキスト、スキル、接続アプリを設定できる。ビジュアルビルダーでブロックや分岐を組み合わせたワークフローを作成できる。これらは公式の機能説明であり、実用性や動作は独立検証していない。

## 目的・背景

- コンテンツ、営業、調査、繰り返しの業務を専門役割に分けて支援するAIエージェントのプラットフォーム。READMEはホスト版と、利用者自身のインフラで運用するセルフホスト版を案内している。

## 依存関係

- READMEはセルフホストの最短方法としてDocker Hubの単一コンテナイメージを案内する。セルフホストではモデルの認証情報またはローカルモデルを利用する。

## 実行条件

- ホスト版は有料サービスで、READMEは試用登録を案内している。セルフホスト版は利用者がインフラ、モデル利用、設定、更新と運用を管理する。単一コンテナと同じイメージを設定するインストーラーはLinux、macOS、Windows向けに案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ホスト版はREADMEの試用登録先から開始する。セルフホスト版は公式の単一コンテナガイドを参照してDockerイメージを起動し、初回起動後にアカウントを作成して管理者に昇格する。接続先URLや詳細要件はガイドで確認する。https://agpt.co/docs/platform/self-hosting/single-container

## 変更履歴

- 2026-12-29: 初回登録
