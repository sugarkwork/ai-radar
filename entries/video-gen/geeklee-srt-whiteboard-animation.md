---
name: "SRT 白板动画 Skill"
genre: "video-gen"
url: "https://github.com/geeklee/srt-whiteboard-animation"
repo: "geeklee/srt-whiteboard-animation"
license: "MIT"
stars: 6320
language: "Python"
created: "2026-07-27"
updated: "2026-07-27"
forks: 957
open_issues: 15
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 12316
archived: false
flags: ["unverified"]
risk_notes: "README 未说明完整依赖清单、支持的操作系统或各渲染选项的适用条件；实际运行条件与效果未独立验证。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/Manorgw/status/2138374817564786940"]
fetched_at: "2026-12-31T03:16:14.531944+00:00"
---

# SRT 白板动画 Skill

## 出来ること

- SRT 字幕から、字幕の叙事順に要素を描画する白板風アニメーションを作成し、MP4 として出力する。README では、字幕を推奨 25〜35 秒のシーンに分け、分镜と配图策略を作成し、要素の区域・順序・時刻・字幕との対応をブラウザのプレビュー台で調整した後、各幕をレンダリングして複数幕を結合する流れを説明している。描画は線画の `ink` の後に `color` を加える構成。

## 目的・背景

- 知識解説、ストーリー口播、講座字幕、短動画の文案を、暖かい米黄色の紙面を背景にした手描き風動画にする用途としてREADMEが紹介している。字幕イベントに沿って絵の要素を順に表示する設計。

## 依存関係

- 依存パッケージの一覧はREADMEに記載されていない。リポジトリ付属の `scripts/prepare_env.py` で独立したPython仮想環境を準備する手順が示されている。

## 実行条件

- READMEに記載された環境準備コマンドは `python scripts/prepare_env.py --check` と `python scripts/prepare_env.py`。準備後は出力される `ENV_P` のPythonインタープリターでレンダリングするよう案内されている。OSやPythonの対応バージョンはREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `python scripts/prepare_env.py --check` を実行し、続けて `python scripts/prepare_env.py` で環境を準備する。2. `python scripts/parse_srt.py <字幕.srt> --target-sec 30 --min-sec 25 --max-sec 35` で字幕を解析して分镜案を作る。3. 分镜を確認後に線稿を用意し、画像と注釈JSONを同名で配置する。4. `assets/preview.html` を開き、シーンフォルダーを読み込んで区域・順序・時刻・字幕対応を調整する。5. README記載の `render_stream_whiteboard.py` コマンドで幕ごとにMP4を出力し、必要に応じて `merge_scenes.py` で結合する。各工程で確認してから次に進むワークフローが記載されている。

## 変更履歴

- 2026-12-31: 初回登録
