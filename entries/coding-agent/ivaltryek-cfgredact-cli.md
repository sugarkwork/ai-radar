---
name: "cfgredact-cli"
genre: "coding-agent"
url: "https://github.com/ivaltryek/cfgredact-cli"
repo: "ivaltryek/cfgredact-cli"
license: "MIT"
language: "Go"
flags: ["unverified"]
risk_notes: "READMEはマスキングを best effort とし、YAMLのブロックスカラー、秘密情報キー配下のJSONオブジェクト、二重エスケープされたJSONなどを未対応としています。画像などの非テキスト、プロンプトに直接含めた秘密情報、未フィルタのツール出力も保護対象外です。Claude Codeではフックがクラッシュまたはタイムアウトすると元の出力が保持されます。README記載の機能・制約であり、独立した実機検証は行っていません。"
stars: 4
forks: 0
open_issues: 0
size_kb: 22
created: "2026-10-29"
updated: "2026-10-29"
archived: false
commits_30d: 0
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2123310342616862854"]
fetched_at: "2026-12-24T22:27:29.897307+00:00"
---

# cfgredact-cli

## 出来ること

- 標準入力のテキストを読み、キーやトークンの形状に基づくマスクを適用して標準出力へ出します。JSONとYAMLには cfgredact による部分木の秘匿処理も適用します。Pi拡張はツール結果にCLIを実行し、CLIの失敗やタイムアウト時はテキスト出力を隠します。Claude Code用フックも用意されています。

## 目的・背景

- コーディングエージェントが読む前に、ツール出力中の秘密情報をマスクするためのCLIと連携機能です。READMEによると、CodexではPostToolUseフックがツール出力を置き換えられないため、ツール結果のフィルタリングには対応していません。

## 依存関係

- CLIの導入にはGoが必要です。Pi連携にはPi、Claude Code連携にはNode.jsが必要です。READMEは各連携でCLIの配置パスを指定しています。

## 実行条件

- Piではリポジトリをcloneし、CLIを ~/.pi/agent/bin に導入して拡張を ~/.pi/agent/extensions にコピーし、Piで /reload を実行します。Claude CodeではCLIとフックを配置し、settings.json の hooks に PostToolUse と PreToolUse の設定を追加します。README記載のPi連携はテキストと構造化ツール結果を処理し、非テキスト内容はそのまま通します。Claude Codeフックは画像・文書・短い文字列をスキップします。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Piの場合はREADME記載の手順でGoとPiを用意し、リポジトリをcloneした後、`GOBIN="$HOME/.pi/agent/bin" go install github.com/ivaltryek/cfgredact-cli@latest` を実行して `pi/cfgredact.ts` を `~/.pi/agent/extensions/` にコピーし、Piで `/reload` を実行します。Claude Codeの場合はREADMEの `claude/redact-output.js` とフック設定例に従います。

## 変更履歴

- 2026-12-24: 初回登録
