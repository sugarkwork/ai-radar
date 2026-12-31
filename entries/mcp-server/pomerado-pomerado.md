---
name: "Pomerado"
genre: "mcp-server"
url: "https://github.com/Pomerado/pomerado"
repo: "Pomerado/pomerado"
stars: 2021
forks: 185
open_issues: 98
size_kb: 33185
language: "TypeScript"
created: "2026-10-05"
updated: "2026-12-31"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/hsianghui/status/2137958824090951915"]
fetched_at: "2026-12-31T11:43:09.602358+00:00"
---

# Pomerado

## 出来ること

- APIのないサイトを含むWebサイト向けに連携を作成し、ローカルのMCPサーバーとして実行できます。端末や自作コードからも呼び出せます。Pomerado Cloudではホスト型REST APIが追加されます。READMEは、連携が決定的に動作し、computer useより高速で信頼性が高いこと、ログインと二要素認証のあるサイトにも対応することを説明しています。これらの速度・信頼性はREADME上の説明で、独立した実測結果は示されていません。

## 目的・背景

- APIがないWebサイトもエージェントから利用できるよう、サイト操作を連携として生成します。READMEによると、生成時にHARファイルや操作記録は不要で、自然言語でタスクを記述します。

## 依存関係

- README記載の前提は、macOSまたはLinux、Node.js 24.21以降のNode 24系、連携生成・レビュー用のOpenAI APIキー、ローカルサーバーを実行できるMCPクライアントです。Chromiumをインストールして利用します。

## 実行条件

- MCP stdioサーバーとして起動します。起動やツール一覧の取得ではブラウザーもモデルも起動せず、mintを開始したときにモデルを呼び出すとREADMEにあります。連携の実行にはモデルリクエストは不要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載の前提条件を用意します。2. `npx -y -p pomerado pomerado-mcp --help`でCLIを確認し、`npx -y -p pomerado playwright install chromium`でChromiumを導入します。LinuxでChromiumのシステムライブラリが不足する場合は`--with-deps`を付けます。3. MCPクライアントに`pomerado-mcp mint --root <絶対パス>`を登録します。サーバー環境から`OPENAI_API_KEY`を読み込みます。4. エージェントにサイト、タスク、読み取り専用か変更操作を含むかを指定して連携の作成を依頼します。書き込み権限を選ぶ場合、ツールはエージェントに事前確認を求めます。

## 変更履歴

- 2026-12-31: 初回登録
