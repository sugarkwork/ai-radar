---
name: "OpenClaw"
genre: "agent-framework"
url: "https://github.com/openclaw/openclaw"
repo: "openclaw/openclaw"
flags: ["unverified"]
risk_notes: "README says the daily update check is enabled by default and sends version and platform details, with approximate location derived from the request. Tools run on the host for the main session unless sandboxing is configured; review the security and sandboxing guides before connecting other users or exposing the Gateway remotely. Supported natural-language inputs and outputs are not specified in the provided README."
stars: 395591
forks: 83071
open_issues: 9637
size_kb: 20003733
language: "TypeScript"
created: "2025-11-24"
updated: "2026-12-03"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ruyi3699/status/2120504315064508482"]
fetched_at: "2026-12-03T06:20:05.520913+00:00"
---

# OpenClaw

## 出来ること

- 自分のコンピューター上で動作するAIアシスタントを、Discord、iMessage、Slack、Teams、Telegram、WhatsAppなどのチャネルで利用できます。Gatewayがセッション、ツール、イベント、チャネル接続を管理し、ホスト型またはローカルのモデルプロバイダーを利用できます。

## 目的・背景

- READMEは、状態・メモリー・認証情報を利用者のハードウェアに置き、モデルやエージェントの実行基盤をプラグインとして切り替えられる構成を説明しています。プロンプトは設定したモデルプロバイダーとチャットプラットフォームに送信されます。

## 依存関係

- 直接インストールする場合はNode.js 24.16.0以降（24系）または26.1.0以降（26系）が必要とREADMEにあります。npmパッケージのインストールにはnpm 11.16以降またはnpm 12が指定されています。モデルプロバイダーやチャネルは別途設定します。

## 実行条件

- インストーラーはmacOS、Linux、Windowsに対応し、必要に応じて対応Node.jsランタイムを用意するとREADMEにあります。導入後にオンボーディングを完了し、モデルアクセスとGatewayを設定します。主セッションのツールは、サンドボックスを構成しない限りホスト上で実行されます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のnpm手順は `npm install -g openclaw@latest --allow-scripts=openclaw` です（npm 11.16以降またはnpm 12）。直接インストールした場合は `openclaw onboard --install-daemon` を実行し、続けて `openclaw gateway status` と `openclaw dashboard` で状態確認とControl UIの起動を行います。インストーラースクリプトを使う方法もREADMEに記載されています。

## 変更履歴

- 2026-12-04: 初回登録
