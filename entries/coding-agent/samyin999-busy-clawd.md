---
name: "busy-clawd"
genre: "coding-agent"
url: "https://github.com/samyin999/busy-clawd"
repo: "samyin999/busy-clawd"
license: "MIT"
stars: 589
language: "TypeScript"
created: "2026-12-25"
updated: "2026-12-28"
forks: 47
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 2754
archived: false
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/RoundtableSpace/status/2137424556524507637"]
fetched_at: "2026-12-28T08:46:26.683096+00:00"
---

# busy-clawd

## 出来ること

- 公式READMEの説明では、Claude Codeのデスクトップアプリとターミナルで動き、作業内容や状態に応じたアニメーションを表示する。サブエージェントごとのミニキャラクター、待機中の動作、利用枠切れ時のスリープ表示などがある。作者は衣装等の品ぞろえを約150点と説明している。

## 目的・背景

- Claude Codeのメッセージ入力欄の上に小さなClawdを表示し、Claudeの作業状況を演出するファンメイドのプラグイン。READMEにはAnthropicが制作・承認・サポートしていない旨が記載されている。

## 依存関係

- READMEに記載された導入条件はGit。Claude Codeのデスクトップアプリまたはコマンドラインからプラグインを追加する。その他の依存関係はREADMEに記載なし。

## 実行条件

- READMEではClaude Codeのデスクトップアプリまたはターミナルで利用可能と説明。Claude起動中に導入した場合は再起動が必要。対応OSなどの詳細はREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- デスクトップアプリでは入力欄横の「+」から「Plugins」→「Add marketplace」を選び、`samyin999/busy-clawd`を入力して「Add plugin」を選択する。CLIでは `claude plugin install busy-clawd --marketplace samyin999/busy-clawd` を実行する。Claudeが起動中なら再起動する。

## 変更履歴

- 2026-12-28: 初回登録
