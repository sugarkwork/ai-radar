---
name: "blueprint"
genre: "3d-motion"
url: "https://github.com/Nyxera0x/blueprint"
repo: "Nyxera0x/blueprint"
license: "MIT"
stars: 561
language: "Python"
created: "2026-11-24"
updated: "2026-11-24"
forks: 74
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 23986
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・作例・動作条件は作者の説明に基づくもので、独立した実機検証は未実施。投稿の「Opus 5.6」や「19 free skills」という主張は、このREADMEでは確認できない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Y0urDumble/status/2136159544203939858"]
fetched_at: "2026-12-24T21:32:00.394537+00:00"
---

# blueprint

## 出来ること

- Claude Code skillとして、手描きスケッチ、販売資料の間取り図、または参考画像から、部屋・壁・開口部などを寸法化してBlenderスクリプトを作成するとREADMEは説明している。各部材を個別オブジェクトとして作り、参照画像とレンダーを見比べて修正する手順、入力上で部材が組み上がる映像や室内ウォークスルーの作成例も掲載。

## 目的・背景

- 住宅の入力資料から、寸法や部材を持つBlenderシーンと、その組み立てを見せる映像を作るためのskill。READMEには中庭住宅、崖上のヴィラ、間取り図から作る集合住宅の例がある。

## 依存関係

- README記載: Claude Code、Blender 4.2以降、Python 3、pillow、ffmpeg。間取り画像を読む場合はopencv-pythonとnumpyも必要。住宅ごとにCC0素材を取得する手順が記載されている。

## 実行条件

- README記載のインストール例: `npx skills add Nyxera0x/blueprint -g -a claude-code`。インストール後、Claude Codeでスケッチ・間取り図・参考画像とともに`/blueprint`を実行する。Blender単体での例として、バックグラウンド実行のbuild.pyおよびfilm.pyコマンドも掲載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Claude Code向けにskillを追加する。2. Blender 4.2以降、Python 3とREADME記載の依存関係を用意する。3. 必要に応じて`houses/courtyard/fetch_assets.py`で素材を取得する。4. Claude Codeで`/blueprint`にスケッチ、間取り図、または参考画像を渡す。

## 変更履歴

- 2026-12-24: 初回登録
