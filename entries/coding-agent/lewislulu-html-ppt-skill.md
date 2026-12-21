---
name: "HTML PPT Studio"
genre: "coding-agent"
url: "https://github.com/lewislulu/html-ppt-skill"
repo: "lewislulu/html-ppt-skill"
stars: 9485
forks: 788
open_issues: 14
size_kb: 9652
language: "HTML"
created: "2026-04-15"
updated: "2026-09-14"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134622845435088966"]
fetched_at: "2026-12-21T00:01:35.852597+00:00"
---

# HTML PPT Studio

## 出来ること

- READMEによると、HTML/CSS/JavaScriptでプレゼンテーションを作成するAgentSkill。36テーマ、15種類の全体テンプレート、36ページレイアウト、27種のCSSアニメーションと20種のCanvas FXを収録。Sキーで発表者ウィンドウを開き、現在・次のスライド、台本、タイマーを表示する。

## 目的・背景

- エージェントによるHTMLスライド制作と、テンプレートを直接使う制作を支援する。発表者画面のプレビューは同じHTMLをiframeで読み込み、BroadcastChannelでウィンドウ間を同期すると作者は説明している。

## 依存関係

- CLI導入にはNode.jsのnpxとskillsパッケージを使用する。手動コピーではNode.jsとCLIは不要。assets/fonts.cssはGoogle Fontsを読み込み、オフラインではシステムフォントにフォールバックする。

## 実行条件

- AgentSkills対応エージェントに登録可能。テンプレートはビルド不要の静的HTML/CSS/JSとしても利用できる。READMEにはClaude Code、Codex、Cursor、OpenCode、Gemini CLI、Windsurfの配置先が掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対応エージェントを使用する場合は `npx skills add https://github.com/lewislulu/html-ppt-skill` を実行し、スライド作成を依頼する。エージェントを使わない場合はリポジトリ内で `./scripts/new-deck.sh my-talk` を実行し、`examples/my-talk/index.html` をブラウザーで開く。

## 変更履歴

- 2026-12-21: 初回登録
