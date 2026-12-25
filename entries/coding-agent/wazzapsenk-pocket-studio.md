---
name: "Pocket Studio"
genre: "coding-agent"
url: "https://github.com/wazzapsenk/pocket-studio"
repo: "wazzapsenk/pocket-studio"
license: "unknown"
stars: 1
language: "Python"
created: "2026-12-23"
updated: "2026-12-24"
forks: 0
open_issues: 3
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 32135
archived: false
flags: ["unverified"]
risk_notes: "添付READMEではライセンス条件を確認できず、GitHub API上のライセンスもunknown。投稿のMIT表記は確認できていない。約100分・約21 USDはREADMEにある作者の制作例で、独立実測ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/CY160909/status/2136298888936169593"]
fetched_at: "2026-12-25T11:29:22.418988+00:00"
---

# Pocket Studio

## 出来ること

- Claude Code内でゲーム制作の依頼を計画に分解し、28の専門ロールへ割り当て、報告と証拠を確認する。READMEは証拠の例としてスクリーンショット、動画、テスト実行結果、ログを挙げ、成果物を作成していない別ロールによるレビューも説明している。

## 目的・背景

- ゲーム制作の企画、開発、美術、音響、テスト、リリース関連の作業を専門ロールに分担させる構成。README掲載のLight Shy制作例は、作者の説明ではアイデアから約100分で制作し、API価格換算で約21 USD。これは作者の報告であり、独立実測ではない。

## 依存関係

- 基本要件はClaude Code、Python 3（標準ライブラリのみ、pipパッケージ不要）、git。ゲームのビルドにはUnity 6とMCP for Unityが必要。Blenderなどは任意ツールとして記載されている。

## 実行条件

- セットアップと新規プロジェクト作成手順はWindows向け。macOSとLinuxは未テストとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeで `/plugin marketplace add wazzapsenk/pocket-studio`、続けて `/plugin install pocket-studio@pocket-studio` を実行して再起動する。ターミナルからはuvを使い `uvx pocket-studio install`。

## 変更履歴

- 2026-12-25: 初回登録
