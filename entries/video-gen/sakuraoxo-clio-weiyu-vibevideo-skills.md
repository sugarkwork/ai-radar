---
name: "喂鱼 AI 剪辑 Skills（weiyu-vibevideo-skills）"
genre: "video-gen"
url: "https://github.com/sakuraoxo-clio/weiyu-vibevideo-skills"
repo: "sakuraoxo-clio/weiyu-vibevideo-skills"
license: "unknown"
flags: ["unverified"]
risk_notes: "README の再生数や成長率は作者の報告であり、編集による因果効果は未確認。macOS の Vision を使用する。渲染助手は信頼できるプロジェクトに限定する必要がある。商用利用には作者の許諾が必要と記載。素材個別の条件は NOTICE.md 参照とされるが未取得。 GitHub APIでライセンスを確認できていません。"
stars: 615
forks: 83
open_issues: 0
size_kb: 39186
language: "TypeScript"
created: "2026-12-05"
updated: "2026-12-05"
archived: false
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Chenfacai0/status/2136227928425861453"]
fetched_at: "2026-12-25T04:20:10.592179+00:00"
---

# 喂鱼 AI 剪辑 Skills（weiyu-vibevideo-skills）

## 出来ること

- Claude Code / Codex 向けに、動画の内容再構成、冒頭、タイトル、表紙、精密編集、字幕、縦動画の仕上げを行う手順を提供する。「人后大字」は人物背後の大文字と双語字幕、「圆窗关系图」は円形の人物窓と関係図を使う演出。作者は運用事例の再生数も報告している。

## 目的・背景

- 話者の発言から要点を整理し、短い縦動画に仕上げる用途。公開版は Remotion を使う構成で、剪映の下書き復号・書き戻しツールは含まない。

## 依存関係

- macOS、Python 3.10 以上、Node 18 以上、ffmpeg が必要。セットアップは .venv を作成する。渲染助手の初回起動では npm ci --ignore-scripts、Chrome、numpy、pillow、fonttools などを導入すると README に記載されている。

## 実行条件

- 人物切り抜きには macOS の Vision を使用する。Codex の既定サンドボックスでは README が案内する外部ターミナルの render_helper が必要。TS/TSX はサンドボックス外で実行されるため、信頼できる工程のみ使用する。素材の利用条件は NOTICE.md を参照。コード等は README 上 CC BY-NC-SA 4.0 で、作者名とリポジトリリンクの表示が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、./setup.sh を実行する。AGENTS.md を読み、動画パスを指定して AI に工程を依頼する。Codex では通常のターミナルで python3 tools/render_helper.py を起動し、別ターミナルで codex を起動する。ケースを確認する場合は python3 cases/prepare_case.py 01-1104-创业是事找人 を実行し、該当ケースへ移動して npm i、npx remotion studio src/index.ts を実行する。ケースには元動画がなく、人物位置は灰色の仮表示となる。

## 変更履歴

- 2026-12-25: 初回登録
