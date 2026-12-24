---
name: "WebArena-Pro"
genre: "eval"
url: "https://github.com/McGill-NLP/webarena-pro"
repo: "McGill-NLP/webarena-pro"
license: "MIT"
stars: 19
language: "PHP"
created: "2026-11-11"
updated: "2026-12-11"
forks: 1
open_issues: 4
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 14
size_kb: 163475
archived: false
flags: ["unverified"]
risk_notes: "投稿にある6カテゴリ、タスク実行ごとの初期状態へのリセット、途中要件の評価、およびCodexとClaude Codeの62.3という結果は、添付READMEでは確認できない。READMEが明記する評価方式はtiered DAG evaluation。これらの投稿上の詳細は未確認。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2123242359085248962"]
fetched_at: "2026-12-24T13:00:37.663219+00:00"
---

# WebArena-Pro

## 出来ること

- ブラウザーエージェントを評価する自己ホスト型ベンチマーク。公式READMEによると、20のWebサイトにまたがる400タスク（dev 100件、test 300件）を含み、マルチモーダル操作とtiered DAG評価に対応する。BrowserGym/AgentLab、Harbor、またはブラウザー・メディア用MCPサービスにつないだ外部エージェントから利用できる。

## 目的・背景

- Webサイト上で動作するエージェントの研究・評価に使うベンチマーク。タスク分割、ウェブサイト一覧、構成、連携方法はREADMEから案内されるベンチマーク概要を参照。投稿では音声・動画を含む評価や複数画面にまたがるタスクを紹介しているが、その詳細と報告されたモデルスコアは添付READMEだけでは確認できない。

## 依存関係

- README記載のBrowserGym/AgentLabクイックスタートではPython 3.12以上、Docker、uvが必要。ChromiumはPlaywright経由でインストールする。HarborおよびMCP連携ではそれぞれのガイドを参照。

## 実行条件

- READMEのクイックスタートは公式リポジトリをcloneし、webarena-pro-bgymでuv sync --python 3.12 --lockedを実行、PlaywrightのChromiumをインストールする手順。devタスク一覧の表示はエージェントやコンテナを起動せずに実行できる。タスク実行にはエージェントと評価器のAPI認証情報を設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのBrowserGym/AgentLab向け手順：リポジトリをcloneしてwebarena-pro-bgymへ移動し、uv sync --python 3.12 --locked、uv run python -m playwright install chromiumを実行。タスク一覧はuv run webarena-pro run --split dev --site nextcloud --listで確認できる。実行例はuv run webarena-pro run --split dev --site nextcloud --task 172,173 --max-steps 50。実行にはエージェントと評価器のAPI認証情報が必要。

## 変更履歴

- 2026-12-24: 初回登録
