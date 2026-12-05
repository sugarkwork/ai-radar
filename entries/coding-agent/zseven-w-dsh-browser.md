---
name: "DSH Browser"
genre: "coding-agent"
url: "https://github.com/ZSeven-W/dsh-browser"
repo: "ZSeven-W/dsh-browser"
license: "MIT"
stars: 9
language: "JavaScript"
created: "2026-08-24"
updated: "2026-09-24"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 42
size_kb: 346
archived: false
flags: ["unverified"]
risk_notes: "READMEが途中で切れているため、後半の仕様・開発情報は未確認。プレリリースで、契約はrc間で変更される可能性がある。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/FiniYang/status/2119443830038831384"]
fetched_at: "2026-11-22T13:22:12.134225+00:00"
---

# DSH Browser

> 出典の確認日時: 2026-11-22 13:21 UTC ～ 2026-11-22 13:22 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- DeepSeek Harness向けに、Chrome／Edge／Chromiumの分離コンテキストを起動し、ページの意味的な要素を観測して、クリック・入力・キー押下・移動・スクロール・選択・ホバーを実行する。コンソールとネットワークのメタデータも制限付きで取得できる。READMEでは、操作結果の「confirmed」はブラウザーが操作を送出したことを示し、アプリケーション上の業務結果の成功を保証しないと説明している。

## 目的・背景

- READMEによると、各Agentに一時的なChrome／Edge／Chromiumユーザーデータ領域を割り当て、個人用ブラウザーへの接続やCSSセレクターのモデルへの公開を避ける設計。Agentは自身のブラウザーコンテキストだけを観測・操作する。

## 依存関係

- README記載の導入要件はNode.js >=24.11.0、pnpm、およびインストール済みのGoogle Chrome、Microsoft Edge、またはChromium。DSH本体は別途インストールする。

## 実行条件

- READMEのQuick startでは、DSHをグローバルインストールし、リポジトリルートでpnpm installとpnpm run buildを実行後、ビルド済みチェックアウトをDSH WebプロファイルにリンクしてDSHを再起動する手順を案内している。本番またはQA対象に対して実行する前に、運用者がナビゲーション許可リストを設定するよう記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：npm install -g @deepseek-ai/dsh@latest、pnpm install、pnpm run buildを実行。次に dsh plugin --profile web add link:/path/to/dsh-browser（絶対パスに置換）を実行してから dsh web を起動する。browser_session_start後にbrowser_observe、最新の参照を使った操作、再観測を行い、終了時にbrowser_session_stopを呼ぶ。

## 変更履歴

- 2026-12-05: 初回登録
