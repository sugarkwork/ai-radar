---
name: "Motion Library Skill"
genre: "coding-agent"
url: "https://github.com/ronkenx9/motion-library-skill"
repo: "ronkenx9/motion-library-skill"
license: "MIT"
stars: 86
language: "Python"
created: "2026-11-16"
updated: "2026-12-18"
forks: 17
open_issues: 2
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 13
size_kb: 1871
archived: false
flags: ["unverified"]
risk_notes: "READMEはffmpeg、yt-dlp、python3、numpy、node、Blender、Chromeを不足時に案内するが、各ワークフローで必要となる依存関係の詳細や実行条件は未確認。README記載の制作効果や機能は作者の説明であり、独立した実用性・再現性の確認はない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135830804446294079"]
fetched_at: "2026-12-24T04:20:39.496403+00:00"
---

# Motion Library Skill

## 出来ること

- CodexまたはClaude Codeにリンクして使う映像制作向けスキル。READMEでは、映像の取得とフレーム・カット・音量・音の分析、参照場面をつないだripomaticの作成、技法インデックスの再構築と検索、Blenderを使ったテキスト演出などの補助スクリプトを説明している。

## 目的・背景

- ブランド映像をフレームごとに分析したライブラリを参照し、映像制作エージェントが技法を調べて新しい映像案に使うことを目的としている。効果や制作品質に関する説明はREADMEに記載された作者の主張。

## 依存関係

- READMEのオンボーディング案内には、必要に応じて導入するツールとしてffmpeg、yt-dlp、python3、numpy、node、Blender、Chromeが挙げられている。個々の機能で必要なツールや任意依存の条件はREADMEから確定できない。

## 実行条件

- README記載の手順は、リポジトリをcloneし、motion-libraryをCodexの ~/.agents/skills/motion-library またはClaude Codeの ~/.claude/skills/motion-library にシンボリックリンクして、bash motion-library/scripts/onboard.sh --library ./my-library を実行するもの。以後、エージェントに制作ブリーフを渡す。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをcloneする。2. motion-libraryディレクトリをCodexまたはClaude Codeのスキルディレクトリへシンボリックリンクする。3. bash motion-library/scripts/onboard.sh --library ./my-library を実行する。4. 制作ブリーフをエージェントに渡す。映像の取り込み例は bash motion-library/scripts/ingest.sh --library ./my-library <slug> '<url>'。READMEには取り込みの上限が480p・150秒と記載されている。

## 変更履歴

- 2026-12-24: 初回登録
