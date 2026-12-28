---
name: "53AI Hub"
genre: "agent-framework"
url: "https://github.com/53AI/53AIHub"
repo: "53AI/53AIHub"
license: "unknown"
stars: 4337
language: "Go"
created: "2025-04-24"
updated: "2026-12-23"
forks: 502
open_issues: 17
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 16
size_kb: 110481
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはREADME上で「Apache 2.0を基に追加制限を加えた53AI Open Source License」とされる。追加制限の具体的な適用条件は、このREADMEの記載だけでは確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Ryrenz/status/2137399393900744791"]
fetched_at: "2026-12-28T11:28:15.443411+00:00"
---

# 53AI Hub

## 出来ること

- AIエージェント、プロンプト、AIツールを掲載・運用するポータルを構築できる。READMEでは、Coze、Dify、FastGPT、RAGFlow、53AI Studioなどとの連携、アプリの公開・分類・並べ替え・権限設定、登録ユーザーや社内ユーザーの運用、カスタムドメイン、クラウドおよびローカルへの導入を挙げている。これらはREADMEに記載された機能説明で、独立した動作検証は行っていない。

## 目的・背景

- 開発者や企業がAIエージェント、プロンプト、AIツールを起動・運用できるAIポータルを構築するためのプロジェクト。READMEは、複雑な連携作業を減らし、技術的背景がない利用者も参加しやすくすることを目的として説明している。

## 依存関係

- Dockerによる導入ではDockerとDocker Composeが必要とREADMEに記載されている。

## 実行条件

- README記載の最小構成はCPU 1コア以上、RAM 2 GiB以上。Community Editionの導入方法としてワンラインインストーラーとDocker Composeが掲載されている。

対応言語: READMEは英語、簡体字中国語、日本語の各READMEへのリンクを示している。これはドキュメントの言語であり、製品機能の自然言語対応範囲はREADMEからは確認できない。（出典: https://github.com/53AI/53AIHub）
日本語対応: 日本語のREADMEは用意されているが、AI機能の日本語入出力対応はこのREADMEから確認できない。（出典: https://github.com/53AI/53AIHub）

## 最短手順

- READMEは推奨手順として `sudo curl -fsSL https://download.53ai.com/install.sh | bash` を示し、実行後は表示される案内に従って初期設定するよう説明している。Dockerを使う場合は公式リポジトリをcloneし、`docker` ディレクトリで `docker compose up -d` を実行する手順が掲載されている。

## 変更履歴

- 2026-12-28: 初回登録
