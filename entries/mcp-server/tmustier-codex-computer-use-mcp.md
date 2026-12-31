---
name: "codex-computer-use-mcp"
genre: "mcp-server"
url: "https://github.com/tmustier/codex-computer-use-mcp"
repo: "tmustier/codex-computer-use-mcp"
license: "MIT"
stars: 110
language: "TypeScript"
created: "2026-07-11"
updated: "2026-12-11"
forks: 20
open_issues: 10
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 33
size_kb: 602
archived: false
flags: ["low-quality", "unverified"]
risk_notes: "READMEは、アダプターが権限プロンプト・アプリ許可リスト・操作ゲート・コンテンツ検査を追加しないこと、Codex Full accessを使うことを明記している。 OpenAIの実験的なapp-server APIとインストール済みChatGPTコンポーネントに依存し、変更される可能性がある。READMEによれば、ブラウザー利用時にChatGPTのブラウザーアクセス許可は不要。Pi/MCPの動作や操作の成否は独立検証していない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/GitTrend0x/status/2138530750399955089"]
fetched_at: "2026-12-31T18:50:17.994966+00:00"
---

# codex-computer-use-mcp

## 出来ること

- Pi拡張またはstdio MCPサーバーとして、ChatGPTにインストールされた公式Computer Useランタイムを利用し、macOSアプリやブラウザーを操作するJavaScriptツールを提供する。Piでは通常のツールとして `cua_repl` と `cua_repl_reset` を登録する。READMEは、アダプター自体がモデルを実行したり操作計画を生成したりしないと説明している。

## 目的・背景

- PiやMCPクライアントからChatGPTのComputer Useランタイムを利用できるようにする独立プロジェクト。OpenAIはこのプロジェクトを作成・推奨していない。

## 依存関係

- macOS、Node.js 22以降、公式ChatGPT macOSアプリとそのComputer Useコンポーネントが必要。Pi連携にはPi 0.99.0以降が必要。ChatGPTを更新後に一度起動し、アカウントで統合Computer Useランタイムが有効になっている必要がある。macOSの画面収録・アクセシビリティ・TCC制御が適用される。

## 実行条件

- macOSのロック解除済みユーザーセッションで実行する。ChatGPTコンポーネントと設定ファイルの標準配置先はREADMEに記載されており、別の場所にある場合は状態ディレクトリ内の `config.json` でパスを指定できる。統合ランタイム未提供のアカウントでは旧式ツールにフォールバックするが、READMEはこれを非推奨とし、ブラウザー操作には統合ランタイムが必要としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Piでは `pi install npm:codex-computer-use-mcp` で導入し、更新後は `/reload` を実行する。MCPサーバーは `npx codex-computer-use-mcp` で起動する。READMEにはPiから `cua.getApp("TextEdit")` を呼び出し、取得したアプリに対してクリック・文字入力・状態取得を行う例がある。

## 変更履歴

- 2026-12-31: 初回登録
