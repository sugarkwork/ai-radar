---
name: "GPT-code-video-skills"
genre: "coding-agent"
url: "https://github.com/zhenbai123/GPT-code-video-skills"
repo: "zhenbai123/GPT-code-video-skills"
license: "MIT"
stars: 449
language: "Python"
created: "2026-12-12"
updated: "2026-12-12"
forks: 57
open_issues: 3
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 10
size_kb: 302
archived: false
flags: ["unverified"]
risk_notes: "動画解析・生成機能、662件の収録数、対応プラットフォーム、実測ベンチマークはREADME上の作者の説明です。独立した動作確認やベンチマークの検証はしていません。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/guochen622/status/2131927585131204769"]
fetched_at: "2026-12-14T01:38:40.583936+00:00"
---

# GPT-code-video-skills

## 出来ること

- 作者は、本リポジトリを主技能名 `video-code-studio` のAgent Skillとして説明しています。READMEによると、参考動画からメタデータ、カット、フレーム、音声を調べてストーリーボードと `VIDEO.md` の骨組みを作る機能、動画スキルのカタログ検索、コードによる動画制作の手順を含みます。これらの機能や効果はREADME記載の説明で、独立した動作確認はしていません。

## 目的・背景

- READMEは、動画制作・編集・解析に関するスキルやツールを分類して検索できるようにし、参考動画の分析やコードによる動画制作を支援することを目的として掲げています。

## 依存関係

- READMEによると、`query_skills.py` はPython 3で動作し、pip依存は不要です。`reverse_video_probe.py` はPython 3に加えてシステムの `ffmpeg` と `ffprobe` が必要とされています。

## 実行条件

- READMEは、標準的な `SKILL.md` と参照資料をAIエージェントの対応するスキルディレクトリへ配置する方法を案内しています。Codex CLI向けの例は `git clone https://github.com/zhenbai123/GPT-code-video-skills.git ~/.codex/skills/video-code-studio` です。CLI検索例は `python3 scripts/query_skills.py --stats`、`python3 scripts/query_skills.py -c story --safe-only -n 15`。動画解析CLIにはPython 3、`ffmpeg`、`ffprobe` が必要とREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順例：1) `git clone https://github.com/zhenbai123/GPT-code-video-skills.git ~/.codex/skills/video-code-studio` でCodex CLIのスキルディレクトリへ取得する。2) エージェントに動画分析やスキル検索を依頼する。CLIで検索する場合は `python3 scripts/query_skills.py --stats` または `python3 scripts/query_skills.py -c story --safe-only -n 15` を実行する。動画解析CLIにはPython 3と `ffmpeg` / `ffprobe` が必要とREADMEに記載されています。

## 変更履歴

- 2026-12-14: 初回登録
