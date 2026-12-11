---
name: "jev-browser"
genre: "agent-framework"
url: "https://github.com/Ying-Kai-Liao/jev-browser"
repo: "Ying-Kai-Liao/jev-browser"
license: "MIT"
stars: 139
language: "JavaScript"
created: "2026-09-16"
updated: "2026-11-30"
forks: 26
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 62
size_kb: 215
archived: false
flags: ["unverified"]
risk_notes: "README記載の速度、タスク成功数、誤完了数、トークン削減量、対応サイト機能は作者の報告であり、独立した実測として確認していない。実利用にはTypeSafeまたはOpenRouterのAPIキーが必要。ページ内容は設定したAPI提供者に送信される。"
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/GitTrend0x/status/2121234250112389441"]
fetched_at: "2026-12-11T13:21:29.737852+00:00"
---

# jev-browser

## 出来ること

- Claudeなどの呼び出し元から一つずつ目標を受け取り、ページ状態をコードで記述してJevに対象要素・操作・値・完了やエラー等を質問し、Playwrightで操作する。スナップショット取得、直接操作、ページ内容の読み取り、スクリーンショット、WebMCPツールの列挙・呼び出しも提供する。READMEは最新実行で42タスク中40件正解、誤った完了判定なしなどを報告しているが、これらは作者の記述。

## 目的・背景

- LLMがページ全体のスナップショットを読む代わりに、ページの記述と操作判断を分担し、呼び出し元のLLMには目標と結果を渡す設計。Jevは自由文を生成せず、確率分布で判断するため、入力候補や値は呼び出し元が用意する。

## 依存関係

- Node.js/npm、PlaywrightとChromium、MCPクライアントが必要。Jev利用にはTypeSafe System One APIキー、またはOpenRouter APIキーを設定する。ページ内容はTypeSafeまたはOpenRouter APIに送信されるとREADMEに記載。

## 実行条件

- Claude Codeプラグイン、npmからのMCPサーバー起動、またはソースからの起動に対応。npm利用時の例は `npx playwright install chromium` に続けて `claude mcp add jev-browser -e TYPESAFE_API_KEY=your-key -- npx -y -p jev-browser jev-browser-mcp`。OpenRouterを使う場合は `OPENROUTER_API_KEY` を設定する。APIキーの登録や呼び出しは行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのMCP手順: 1) Chromiumを `npx playwright install chromium` で用意する。2) `claude mcp add jev-browser -e TYPESAFE_API_KEY=your-key -- npx -y -p jev-browser jev-browser-mcp` を実行し、APIキーを設定してMCPサーバーを登録する。3) MCPクライアントから `browser_open`、`browser_do` などのツールを使う。初回ブラウザー呼び出し時にPlaywright用Chromiumをダウンロードする場合があるとREADMEに記載。

## 変更履歴

- 2026-12-11: 初回登録
