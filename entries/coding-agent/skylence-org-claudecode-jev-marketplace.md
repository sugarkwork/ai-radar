---
name: "claudecode-jev-marketplace"
genre: "coding-agent"
url: "https://github.com/skylence-org/claudecode-jev-marketplace"
repo: "skylence-org/claudecode-jev-marketplace"
stars: 0
forks: 0
open_issues: 1
size_kb: 704
language: "Shell"
created: "2026-12-06"
updated: "2026-12-29"
archived: false
license: "unknown"
commits_30d: 41
commits_90d: 55
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2130293911742480675"]
fetched_at: "2027-01-02T02:03:27.010258+00:00"
---

# claudecode-jev-marketplace

## 出来ること

- JevをClaude Codeのイベント境界で使うプラグインを含むマーケットプレイス。READMEでは、依存バージョンの根拠確認を行うPreToolUseフックと、確認可能な事実への留保を検出するStopフックを説明している。herdr-agent-org向けにはdispatch時のtier gaugeとaccept時のreview gateを記載。これらの機能説明はリポジトリ作者によるもので、独立した動作実測ではない。

## 目的・背景

- READMEはJevを、状態と型付き質問を送り、型付き回答と確率を受け取る判断用モデルとして位置づける。Jevを毎ツール呼び出しではなくstop、dispatch、acceptなどのイベント境界で呼び出し、正規表現・算術・事実確認で済む判断には使わない方針を示している。

## 依存関係

- Jevを使うにはTypeSafe APIキーが必要。READMEではキーを `~/.config/typesafe/api_key` に保存する方法、`TYPESAFE_API_KEY` 環境変数、macOS Keychainを案内し、キーがない場合はJev呼び出しがfail-openになると説明している。MarketplaceのインストールにはClaude Codeのプラグインコマンドを使う。

## 実行条件

- READMEはキーの保存方法がWindows、macOS、Linuxで同様に使えると記載。`claudecodemonitor-hud-mod` はClaude Code 2.1.287以降が必要と記載されている。その他のプラグインごとのOS・バージョン要件はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeで `/plugin marketplace add skylence-org/claudecode-jev-marketplace` を実行し、必要なプラグインを `/plugin install jev@claudecode-jev-marketplace` などで導入する。TypeSafe APIキーを `~/.config/typesafe/api_key` に1行で保存してClaude Codeを再起動し、`/jev:setup` を実行する。詳細な導入順は公式READMEを参照。

## 変更履歴

- 2027-01-02: 初回登録
