---
name: "SQLBot"
genre: "rag"
url: "https://github.com/dataease/SQLBot"
flags: ["unverified"]
risk_notes: "READMEによるとFIT2CLOUD Open Source LicenseにはGPLv3に追加制限がある。標準認証情報と特権コンテナを使用する手順のため、公開前に認証情報と権限を確認する必要がある。 GitHub APIでライセンスを確認できていません。"
repo: "dataease/SQLBot"
stars: 7349
forks: 981
open_issues: 9
size_kb: 27319
language: "JavaScript"
created: "2025-04-21"
updated: "2026-12-21"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/zhangcheng0688/status/2121985961194315778"]
fetched_at: "2026-12-21T12:12:37.858729+00:00"
---

# SQLBot

## 出来ること

- 自然言語でデータを質問し、SQL生成を通じて必要な情報や可視化を取得する。READMEではワークスペース単位の分離、データ権限設定、Web埋め込み、MCP連携、SQL例や用語集の管理を説明している。

## 目的・背景

- LLMとRAGを利用して、対話形式のBI分析を行うためのシステム。業務用語やSQL例を設定し、質問とデータ構造の対応を調整できる。

## 依存関係

- 公式の導入手順ではDockerを使用する。利用開始には大規模言語モデルとデータソースの設定が必要。

## 実行条件

- LinuxサーバーとDockerを準備する。READMEのコマンドは8000・8001番ポートを公開し、データ保存先をマウントして特権モードで起動する。ライセンスはFIT2CLOUD Open Source License。READMEではロゴ・著作権情報の変更を禁止し、派生物にGPLv3の公開義務を課すと説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. LinuxサーバーにDockerを導入する。
2. 公式READMEの「安装部署」にあるdocker runコマンドで起動する。
3. ブラウザーで http://<サーバーIP>:8000/ を開く。
4. README記載の初期認証情報でアクセスし、モデルとデータソースを設定する。外部公開前に初期認証情報を変更する。

## 変更履歴

- 2026-12-22: 初回登録
