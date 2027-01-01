---
name: "Pixel City Atlas"
genre: "coding-agent"
url: "https://github.com/DanisFabric/pixel-city-atlas"
flags: ["unverified"]
risk_notes: "同梱のNB3 Pixel Craft素材は別の利用条件に従います。READMEは詳細を別ファイルに案内していますが、その条件は今回の入力資料では確認できません。"
repo: "DanisFabric/pixel-city-atlas"
stars: 32
forks: 4
open_issues: 0
size_kb: 13816
language: "JavaScript"
created: "2026-12-31"
updated: "2027-01-01"
archived: false
license: "MIT"
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2138908084068290946"]
fetched_at: "2027-01-01T13:09:45.921455+00:00"
---

# Pixel City Atlas

## 出来ること

- 地図や写真を参照して、実在の街区を編集可能なアイソメトリック・ピクセルシティとして作るためのエージェントスキルです。場所や経路は plan.json、建物の描画や街の人々のアニメーションは scene.js で編集できます。生成物は index.html としてブラウザーでオフライン閲覧できます。

## 目的・背景

- 街区の地理や写真を確認しながら、歩行者・交通・船などの動きを含むシーンを組み立てる用途です。Tidewickという架空の港のデモが同梱されています。

## 依存関係

- エージェントで使う場合は、ファイルを読めて Python 3 を実行できるエージェントが必要です。オフラインデモは Python 3 と同梱アートのみで実行できます。新規プロジェクトでは既定でNB3 Pixel Craftのスキルを確認・導入し、追加のアートツールにPythonパッケージが必要となる場合があります。

## 実行条件

- READMEにはClaude Code、Codex、Cursor、Gemini CLI、OpenCode向けの導入例があります。WindowsではPowerShellから py -3、macOS/Linuxでは python3 を使う手順が掲載されています。オフラインデモのページは生成後に index.html をブラウザーで直接開けます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Skills CLIで `npx skills add DanisFabric/pixel-city-atlas -g` を実行して導入します。エージェントに Tidewick デモを `./my-pier` に `--waterfront --offline` 付きで作成し、レビューしてローカルページを開くよう依頼できます。端末から実行する場合は `python3 "$SKILL/scripts/atlas.py" new ./my-pier --waterfront --offline`、続けて `python3 "$SKILL/scripts/atlas.py" review ./my-pier` を実行し、`my-pier/index.html` を開きます。

## 変更履歴

- 2027-01-01: 初回登録
