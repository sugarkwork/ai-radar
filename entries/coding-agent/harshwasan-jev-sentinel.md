---
name: "jev-sentinel"
genre: "coding-agent"
url: "https://github.com/harshwasan/jev-sentinel"
repo: "harshwasan/jev-sentinel"
stars: 15
forks: 0
open_issues: 0
size_kb: 1009
language: "TypeScript"
created: "2026-09-19"
updated: "2026-12-15"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 7
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2132830748084212010"]
fetched_at: "2026-12-16T15:32:55.929485+00:00"
---

# jev-sentinel

## 出来ること

- READMEによると、Jevの判定を使い、エージェントのツール実行前に意図・リスク・引数中の事実主張を確認し、ツール出力に含まれるAI向け指示や返信中の有害内容・注入指示を検査する。PiとClaude Codeは必要に応じて承認を求め、Codex CLIはレビューが必要な呼び出しを拒否する。READMEは、判定が表示中の証拠に基づくモデル判断であり、情報源の正確さやツールの成功を証明するものではないと説明している。

## 目的・背景

- READMEは、ツール名だけに基づく許可確認では、要求した操作かどうかを判断できないという問題を挙げ、Jevに提案操作について質問し、その確率を使って実行・レビュー・警告を決める仕組みとして説明している。

## 依存関係

- TypeSafeのJevを使用し、READMEの導入手順ではTypeSafe APIキー（TYPESAFE_API_KEY）が必要。Claude CodeとCodex CLIのプラグインはTypeScriptソースからフックを実行するため、Node.js 22.18以降がPATH上に必要で、ビルド手順は不要とされる。

## 実行条件

- README記載の対応先はPi拡張、Claude Codeプラグイン、Codex CLIプラグイン。設定はPiでは ~/.pi/agent/jev-sentinel.json、Claude CodeとCodexでは ~/.jev-sentinel/config.json に置くか、JEV_SENTINEL_CONFIGで指定する。baseUrlにはHTTPSが必要とされる。Codexはレビューが必要な呼び出しを拒否し、Claude Codeのような一度限りの承認プロンプトはない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. エージェントを実行するシェルでTYPESAFE_API_KEYを設定する（PowerShellでは `$env:TYPESAFE_API_KEY = "..."`）。2. Piは `pi install git:github.com/harshwasan/jev-sentinel`、Claude Codeは `/plugin marketplace add harshwasan/jev-sentinel` の後に `/plugin install jev-sentinel@jev-sentinel-marketplace`、Codex CLIは `codex plugin marketplace add harshwasan/jev-sentinel` の後に `codex plugin add jev-sentinel@jev-sentinel-marketplace` を実行する。これらはREADME記載の手順であり、ここでは実機での動作確認をしていない。

## 変更履歴

- 2026-12-16: 初回登録
