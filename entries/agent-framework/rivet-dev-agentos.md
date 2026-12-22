---
name: "agentOS"
genre: "agent-framework"
url: "https://github.com/rivet-dev/agentos"
repo: "rivet-dev/agentos"
stars: 4971
forks: 290
open_issues: 162
size_kb: 614088
language: "Rust"
created: "2024-02-07"
updated: "2026-12-14"
archived: false
license: "Apache-2.0"
commits_30d: 37
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/hsianghui/status/2134432904692519151"]
fetched_at: "2026-12-21T13:55:30.008284+00:00"
---

# agentOS

## 出来ること

- Linux互換VMでファイル、プロセス、端末、ネットワークを扱う。JavaScript、TypeScript、Pythonの実行用APIも提供する。ホスト型はRust製Rivet actorをTypeScript契約経由で操作する。組み込み型は信頼できるNode.jsアプリ向け。

## 目的・背景

- 分離されたワークロードをVMで扱い、ホスト型と組み込み型の両方から操作できる構成。ホスト型ではホストパスやホスト関数を受け付けない。

## 依存関係

- 組み込み型は @rivet-dev/agentos、ホスト型は追加で rivetkit を使用する。Wasmtimeの選択には対応するsidecar executorが必要。

## 実行条件

- 組み込み型は信頼できるNode.jsアプリ向け。スタンドアロンWASMコマンドは既定でV8を使用する。ホスト型のファイルシステム設定はシリアライズ可能な許可済み記述子に限定される。OS別要件はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npm install @rivet-dev/agentos を実行。AgentOsをimportし、await AgentOs.create() でVMを作成する。vm.filesystem.writeFile("/tmp/hello.txt", "hello\n") で書き込み、vm.process.exec("cat /tmp/hello.txt", { output: { capture: "all" } }) で出力を取得する。finallyで await vm.dispose() を呼ぶ。ホスト型では npm install @rivet-dev/agentos rivetkit を使用する。

## 変更履歴

- 2026-12-22: 初回登録
