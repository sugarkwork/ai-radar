---
name: "video-director"
genre: "video-gen"
url: "https://github.com/uniqaiapp/video-director"
repo: "uniqaiapp/video-director"
stars: 6
forks: 4
open_issues: 0
size_kb: 2030
language: "Python"
created: "2026-10-28"
updated: "2026-12-07"
archived: false
license: "MIT"
commits_30d: 5
commits_90d: 10
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/JamesDa55049936/status/2136477083102826521"]
fetched_at: "2026-12-26T12:01:52.606267+00:00"
---

# video-director

## 出来ること

- 1行のアイデアから2秒刻みのストーリーボードを作成し、Kling 3.0、Veo 3、Wan 2.5、Seedance 2.0、Runway Gen-4向けに形式を整えたプロンプトを出力する。カメラ移動、レンズ、照明、動き、音、ネガティブ項目などを扱う。READMEによると、構造やモデル上限を検査するが、品質スコアやベンチマークはない。

## 目的・背景

- 同じストーリーボードを各モデルのプロンプト形式に合わせて出力し、ショットの時間配分やカメラ、照明、音などを整理するためのツール。READMEは、クリップの品質は各ビートの内容に依存すると説明している。

## 依存関係

- READMEは依存関係を「0」とし、Pythonスクリプトは追加依存なしで動くと説明している。

## 実行条件

- ブラウザー版またはPythonスクリプトとして利用できる。Quickstartでは `python3` を使う。README記載のCLI手順は `git clone https://github.com/uniqaiapp/video-director`、`python3 scripts/storyboard.py new --idea "latte art at dawn" -o board.json`、続いて `check` と `render` を実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、`scripts/storyboard.py new --idea "latte art at dawn" -o board.json` で雛形を作成する。空欄を埋めた後、`python3 scripts/storyboard.py check examples/latte-art-dawn.json --model kling` で検査し、`python3 scripts/storyboard.py render examples/latte-art-dawn.json --model kling` でプロンプトを出力する。

## 変更履歴

- 2026-12-26: 初回登録
