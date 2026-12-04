---
name: "cinematic-video"
genre: "video-gen"
url: "https://github.com/mylxsw/cinematic-video-skill"
repo: "mylxsw/cinematic-video-skill"
license: "MIT"
stars: 22
language: "TypeScript"
created: "2026-09-28"
updated: "2026-09-28"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 70
archived: false
flags: ["unverified"]
risk_notes: "READMEは、Remotionのライセンスについて個人・小規模チームは無料、大企業は会社ライセンスが必要と記載。商用利用前に条件を確認すること。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/HeLi8866/status/2126553748701102353"]
fetched_at: "2026-11-28T21:33:19.514686+00:00"
---

# cinematic-video

## 出来ること

- Claude Code向けスキルと実行可能なプロジェクト雛形を提供する。READMEでは、動画の brief から調査、ストーリー、シーン、音楽、レイアウト検査、レンダリング、納品までを扱い、Remotionによる1080p MP4、720p共有用コピー、出典付きタイムライン文書の生成を説明している。

## 目的・背景

- 映像制作の一連の工程をエージェント向けワークフローとしてまとめ、タイムラインを映像と音楽で共有するテンプレートを提供する。

## 依存関係

- テンプレートの要件としてNode 18以上、ffmpeg、uvを含むPython 3.10以上をREADMEに記載。RemotionがChromiumをダウンロードする。セットアップ時にGoogle Fontsからフォントを取得する。

## 実行条件

- Claude Codeではスキルを ~/.claude/skills/cinematic-video に配置して利用する。テンプレートを直接使う場合は、複製後に tools/setup.sh を実行し、video/src/timeline.json と video/src/scenes.tsx を編集して tools/build.sh を実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone https://github.com/mylxsw/cinematic-video-skill ~/.claude/skills/cinematic-video`。テンプレートを直接使う場合は `cp -r ~/.claude/skills/cinematic-video/template my-film && cd my-film`、`bash tools/setup.sh`、タイムラインとシーンを編集し、`bash tools/build.sh my-film`。

## 変更履歴

- 2026-12-04: 初回登録
