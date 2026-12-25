---
name: "Ralph"
genre: "coding-agent"
url: "https://github.com/gemini-cli-extensions/ralph"
repo: "gemini-cli-extensions/ralph"
license: "Apache-2.0"
stars: 339
language: "Shell"
created: "2026-01-27"
updated: "2026-02-02"
forks: 27
open_issues: 7
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 7582
archived: false
flags: ["unverified"]
risk_notes: "READMEの「安定したコンテキスト」や信頼性向上などの説明は作者による設計・効果の主張で、独立した動作検証は未確認。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/RealMarvelX/status/2133415376314683645"]
fetched_at: "2026-12-25T09:42:23.149652+00:00"
---

# Ralph

## 出来ること

- Gemini CLIのエージェント作業を複数ターンにわたって繰り返し、完了条件または反復上限に達するまで継続する拡張。READMEでは、`/ralph:loop`でタスクを開始し、`--max-iterations`で上限、`--completion-promise`で完了判定文字列を指定する方法を説明しています。`/ralph:cancel`で停止し、`/ralph:help`でヘルプを表示できます。

## 目的・背景

- READMEによると、各ターンの終了時にAfterAgentフックが状態を評価し、継続時には元のプロンプトで新しいターンを開始します。会話コンテキストを引き継がず、ファイルやGit履歴に残った作業状態を使う設計とされています。これはREADMEに記載された設計説明であり、信頼性や成果の独立検証を示すものではありません。

## 依存関係

- Gemini CLIの拡張として導入します。READMEはフックの有効化と、拡張ディレクトリを`~/.gemini/settings.json`の`context.includeDirectories`に追加する設定を案内しています。

## 実行条件

- READMEの設定例では`hooksConfig.enabled`を`true`にします。導入コマンドは`gemini extensions install https://github.com/gemini-cli-extensions/ralph --auto-update`です。反復回数の既定値は5回と記載されています。安全設定の節ではサンドボックスモードでの実行を推奨しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載のコマンドで拡張をインストールします。2. `~/.gemini/settings.json`でフックを有効にし、`~/.gemini/extensions/ralph`を`context.includeDirectories`に追加します。3. Gemini CLIで`/ralph:loop "タスクと完了条件" --max-iterations 10`のように実行します。必要なら`--completion-promise "TASK_COMPLETE"`を指定し、停止時は`/ralph:cancel`を使います。

## 変更履歴

- 2026-12-25: 初回登録
