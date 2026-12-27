---
name: "BuzzRadar（爆点雷达）"
genre: "other"
url: "https://github.com/wquguru/buzzradar"
repo: "wquguru/buzzradar"
license: "MIT"
stars: 9
language: "TypeScript"
created: "2026-12-10"
updated: "2026-12-21"
forks: 1
open_issues: 0
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 15
size_kb: 23397
archived: false
flags: ["unverified"]
risk_notes: "実データ利用にはMonid APIキー、LLM APIキー、管理トークンが必要。README記載の機能・費用・性能は作者の説明であり、独立検証は未実施。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/wquguru/status/2131274871015686534"]
fetched_at: "2026-12-27T20:26:46.573433+00:00"
---

# BuzzRadar（爆点雷达）

## 出来ること

- X、TikTok、Reddit、YouTubeを定期的に検索して、話題の概要、熱度や48時間の伸び、推移、証拠投稿、投稿の切り口をまとめる。話題の記録、検索、Agent SkillとMarkdown要約APIもREADMEに記載されている。

## 目的・背景

- 自分で定義した関心分野を監視し、注目トピックや投稿の証拠を確認してコンテンツの題材探しや振り返りに使うためのセルフホスト型ツール。

## 依存関係

- 実データの収集にMonid、話題の分類・要約にLLM APIを使用する。READMEではOpenRouter上のqwen/qwen3.7-flashを既定とし、OpenAI互換APIも利用可能としている。ローカル実行時はGo 1.26、Node 26、pnpm 11が必要と記載。

## 実行条件

- デモはリポジトリをcloneして`make demo`でDocker Compose起動。実データでは`.env`に`MONID_API_KEY`、`BUZZRADAR_LLM_API_KEY`、`BUZZRADAR_ADMIN_TOKEN`を設定して`make up`を実行する。Dockerを使わない場合はGo 1.26、Node 26、pnpm 11が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/wquguru/buzzradar && cd buzzradar`
2. デモデータで試す場合は`make demo`を実行。
3. 実データを使う場合は`.env.example`を`.env`へコピーし、必要な3つの値を設定して`make up`を実行。

## 変更履歴

- 2026-12-27: 初回登録
