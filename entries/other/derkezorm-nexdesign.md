---
name: "nexdesign"
genre: "other"
url: "https://github.com/DerKezorm/nexdesign"
repo: "DerKezorm/nexdesign"
license: "AGPL-3.0"
stars: 10
language: "TypeScript"
created: "2026-12-09"
updated: "2026-12-20"
forks: 2
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 927603
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文はテンプレート数を1,000と主張していますが、添付READMEは3,200と記載しています。README記載の数を採用します。 投稿文はテンプレート数を1,000としていますが、添付READMEは3,200と記載しています。READMEの記述を掲載し、投稿との不一致を記録しました。READMEは初回公開版として不具合があり得る旨も記載しています。作者が日常利用しているという説明を独立検証済みの事実としては扱っていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/CY160909/status/2131284592661344729"]
fetched_at: "2026-12-27T19:45:05.400199+00:00"
---

# nexdesign

## 出来ること

- セルフホスト型のデザインツール。投稿・ストーリー、チラシ、ポスター、カード、スライド、動画をテンプレートまたは白紙から作成し、画像、PDF、スライドデッキ、動画として書き出せるとREADMEに記載されています。テンプレート数はREADMEでは3,200で、ドイツ語と英語のテンプレートと説明されています。REST APIとMCPサーバーからテンプレート検索、ページ書き出し、テンプレートを使ったデザイン作成が可能との記載があります。

## 目的・背景

- 家族、クラブ、小規模チーム向けに自前サーバーでデザインを作成・共有する用途としてREADMEに紹介されています。投稿者は、テンプレートを使った定型デザイン作成や、MCP経由でAgentからデザインを作成・書き出す用途を紹介しています。

## 依存関係

- README記載の起動例はDocker Composeでコンテナイメージを利用する方法です。編集、ダウンロード、背景除去はブラウザー内で行われ、API・MCPなどがページを描画するときにヘッドレスChromiumを起動すると説明されています。

## 実行条件

- READMEの例では `ghcr.io/derkezorm/nexdesign:latest` を使い、ホストの8690番ポートをコンテナの8000番に割り当て、`./data` を `/data` にマウントします。`docker compose up -d` の後、`http://<your-host>:8690` を開き、初回アカウントを作成します。イメージは `linux/amd64` と `linux/arm64` 向けと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDocker Compose例を設定し、`docker compose up -d` を実行します。ホストの8690番ポートで開き、初回アカウント作成に必要なセットアップコードを `docker logs nexdesign` で確認します。

## 変更履歴

- 2026-12-27: 初回登録
