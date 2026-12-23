---
name: "Pi Bot"
genre: "coding-agent"
url: "https://github.com/pibotspace/PiBot"
repo: "pibotspace/PiBot"
license: "Apache-2.0"
stars: 1042
language: "TypeScript"
created: "2026-11-21"
updated: "2026-12-23"
forks: 153
open_issues: 11
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 137303
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・手順であり、実機での動作や実用性・再現性は独立に確認していません（unverified）。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/0xGky/status/2135619159870296313"]
fetched_at: "2026-12-23T21:30:19.504615+00:00"
---

# Pi Bot

## 出来ること

- 公式READMEによると、Pi Botは自分のPC上で名前・役割・モデル・権限・記憶を設定したBotを動かすデスクトップアプリです。Botとの個別チャットやグループチャットで、選択した作業フォルダ内の計画、コマンド実行、ファイル編集、Bot間の作業引き継ぎを行えます。ツール呼び出しはポリシーエンジンを通り、コマンドはサンドボックスで実行され、変更内容を確認できます。Androidアプリからエンドツーエンド暗号化接続で操作の承認ができるとREADMEは説明しています。

## 目的・背景

- READMEは、チャット・ファイル・記憶・キーをローカルに保ち、選択したモデルプロバイダー以外にはプロンプトを送らない設計を掲げています。また、危険な操作の承認をユーザーに求め、コマンドや外部送信を監査ログに記録すると説明しています。これらはREADME記載の設計・機能説明であり、独立した実測結果ではありません。

## 依存関係

- ソースからビルドする場合、README記載の要件は`.nvmrc`で指定されたNode.jsとpnpm 12です。モデル利用方法としてOllama、OpenRouter、ユーザー自身のAPIキー、対応するサブスクリプションサインインが記載されています。

## 実行条件

- README記載の対応デスクトップ環境はmacOS 13 Ventura以降、Windows 10/11、64ビットLinuxです。Androidアプリも案内されています。Windows版はコード署名証明書による署名がまだなく、SmartScreenが表示された場合の案内があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- デスクトップアプリを公式サイト（https://pibot.space）からダウンロードし、READMEが案内するGetting started（docs/guide/en/01-getting-started.md）に従います。ソースから開発起動する場合は、`git clone https://github.com/pibotspace/PiBot.git`、`cd PiBot`、`nvm use`、`pnpm install`、`pnpm dev`を実行します。

## 変更履歴

- 2026-12-23: 初回登録
