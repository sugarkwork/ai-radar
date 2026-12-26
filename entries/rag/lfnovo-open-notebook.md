---
name: "Open Notebook"
genre: "rag"
url: "https://github.com/lfnovo/open-notebook"
repo: "lfnovo/open-notebook"
stars: 43261
forks: 4990
open_issues: 159
size_kb: 16839
language: "TypeScript"
created: "2024-10-21"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 53
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/stretchcloud/status/2136417924990832821"]
fetched_at: "2026-12-26T00:33:24.288735+00:00"
---

# Open Notebook

## 出来ること

- PDF、動画、音声、Webページなどのマルチモーダルなコンテンツを整理し、全文・ベクトル検索、資料を参照するチャット、複数話者のポッドキャスト生成に利用できるとREADMEに記載されています。AIプロバイダーはクラウドとローカルを含む複数の選択肢があると説明されています。

## 目的・背景

- READMEは、NotebookLMのオープンソースでプライバシーを重視した代替を掲げています。データを自分で管理し、AIプロバイダーを選び、セルフホストできることをプロジェクトの特徴として説明しています。

## 依存関係

- Quick Startの前提条件はDocker Desktop（macOS・Windows）またはDocker EngineとComposeプラグイン（Linux）です。AIプロバイダーのAPIキー、またはOllamaなどのローカルモデルサーバーも必要です。AnthropicとGroqには埋め込みモデルがないため、READMEは埋め込みモデルを提供する別プロバイダーとの併用を案内しています。

## 実行条件

- README記載のDocker Compose手順では、`docker-compose.yml`を取得し、`OPEN_NOTEBOOK_ENCRYPTION_KEY`を設定してから`docker compose up -d`を実行します。起動後はUIからAIプロバイダーを設定し、少なくとも言語モデルと埋め込みモデルを追加します。READMEはUIとAPIのポートが既定で全ネットワークインターフェースに公開され、既定ではパスワードがないと注意しています。

対応言語: READMEが列挙するUI言語: 英語、アラビア語、ベンガル語、カタルーニャ語、中国語（簡体字・繁体字）、フランス語、ドイツ語、インドネシア語、イタリア語、日本語、ペルシア語、ポーランド語、ポルトガル語、ロシア語、スペイン語、トルコ語。これはUIの言語一覧であり、生成・音声機能の対応言語を示すものではない。（出典: https://github.com/lfnovo/open-notebook）
日本語対応: READMEはUI言語として日本語を列挙している。AIによる文章・ポッドキャスト生成の日本語対応は、このREADMEの記載だけでは確認できない。（出典: https://github.com/lfnovo/open-notebook）

## 最短手順

- READMEのQuick Startに従い、公式リポジトリの`docker-compose.yml`を取得します。`.env`に長いランダム値の`OPEN_NOTEBOOK_ENCRYPTION_KEY`を設定し、`docker compose up -d`で起動します。UIのModelsからプロバイダーを設定し、言語モデルと埋め込みモデルを追加して既定モデルを割り当てた後、ノートブックを作成して資料を追加します。共有ネットワークからアクセス可能な環境では、起動前にREADME記載のポート制限または`OPEN_NOTEBOOK_PASSWORD`設定を行います。

## 変更履歴

- 2026-12-26: 初回登録
