---
name: "WorldMax"
genre: "video-gen"
url: "https://github.com/jankinf/WorldMax"
flags: ["unverified"]
risk_notes: "READMEの6ショット・60.5秒は作者の生成例。生成には課金が発生する場合がある。ローカル設定の診断成功はAPIやモデルへのアクセスを保証しない。"
repo: "jankinf/WorldMax"
stars: 26
forks: 2
open_issues: 1
size_kb: 32762
language: "Python"
created: "2026-12-10"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Machinedelusion/status/2133609920390148481"]
fetched_at: "2026-12-25T02:28:33.460406+00:00"
---

# WorldMax

## 出来ること

- アイデアや脚本から複数ショットの映像を生成する。コーディングエージェントがThree.jsで動作とカメラを配置し、ブラウザーで描画した粗いアニメーションを参照画像とともに動画モデルへ渡す。生成済みクリップの再利用、途中再開、Web画面での絵コンテ編集に対応するとREADMEは説明している。

## 目的・背景

- ショット間の動作や構図の連続性をコードで指定する映像生成パイプライン。READMEではDeepSeek V4.1 Flash、Seedream、MiniMax-H3を使った60.5秒・6ショットの作例を紹介している。

## 依存関係

- Bash、uv、Python 3.10以上、FFmpeg 6以上とffprobe、対応コーディングCLIが必要。WebワークスペースにはNode.jsとnpmが必要で、Node.js 22を推奨。ブラウザー描画用にPlaywrightのChromiumを導入する。

## 実行条件

- 既定のゲートウェイ方式はローカルGPUやモデル重みを必要としない。`.env`にゲートウェイURL、APIキー、テキスト・画像・動画モデルIDを設定する。対応コーディングCLIはCodex、Claude Code、Copilot。Codexのローカルログインを使う場合も映像生成全体が契約内に含まれるとは記載されていない。設定先サービスにプロンプトやメディアが送信され得る。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、ルートで `uv sync --locked --no-dev`、`source .venv/bin/activate`、`python -m playwright install chromium` を実行する。`.env.example`を`.env`にコピーして接続設定を行い、`./worldmax doctor` でローカル環境を確認する。`./worldmax generate "A robot waters a sunflower in a greenhouse" --plots 3 --shots 3 --shot-seconds 5` で生成する。設定確認だけなら `--dry-run` を追加する。中断時は `./worldmax resume outputs/JOB` で再開できる。

## 変更履歴

- 2026-12-25: 初回登録
