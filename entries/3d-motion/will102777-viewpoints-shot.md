---
name: "viewpoints-shot"
genre: "3d-motion"
url: "https://github.com/will102777/viewpoints-shot"
repo: "will102777/viewpoints-shot"
stars: 9
language: "JavaScript"
created: "2026-12-12"
updated: "2026-12-12"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 19531
archived: false
license: "MIT"
flags: ["unverified"]
risk_notes: "READMEでは、plannerが場所情報を送信せずモデルも呼び出さないと説明されている。AIアシスタントが返すプランの現地情報や形状は、実際の参照資料と照合するよう記載されている。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132724840394309869"]
fetched_at: "2026-12-26T10:45:45.313646+00:00"
---

# viewpoints-shot

## 出来ること

- 場所名を入力してCreative briefまたはCamera plan用の指示文を作成し、好みのAIアシスタントに渡せる。返されたJSONプランを読み込んでカメラ経路をスクラブし、JSONまたはCSVに出力できる。手動編集も可能。plannerは場所情報を送信せず、モデルを呼び出さないとREADMEに記載。

## 目的・背景

- セット制作前にカメラ移動やカットをリハーサルするためのプロジェクト。READMEにはTaipei 101など4地点の例がある。Taipeiの簡略化されたBlenderシーンが含まれ、詳細な制作セットは別物と説明されている。

## 依存関係

- plannerはZIPを展開してindex.htmlをブラウザーで開けばオフライン利用でき、登録やAPIキーは不要。Blender生成スクリプトはBlender 4.5 LTSを使用。ショットのタイミング確認やカメラシート出力にはPython 3.10以降を使い、pipパッケージは不要とREADMEに記載。

## 実行条件

- plannerはブラウザーで利用するか、ZIP展開後にindex.htmlを開く。Blenderタイムライン生成はBlender 4.5 LTSをPATHに通し、README記載のコマンドで実行する。例のBlenderシーンもBlender 4.5 LTSで開く手順。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. plannerを開くか、GitHubのZIPを展開してindex.htmlを開く。2. New locationで場所を入力し、Creative briefまたはCamera planを選ぶ。3. 生成された指示を任意のAIアシスタントに渡す。Camera planの場合は返されたJSONをImportから読み込み、経路を確認・編集する。4. Blender用にはJSONを出力し、Blender 4.5 LTSで `blender -b --factory-startup --python-exit-code 1 -P blender/build.py -- examples/taipei.json --out walk.blend` を実行する。READMEは生成物として各ショットの編集可能なカメラ、焦点ターゲット、移動経路、タイムラインマーカーを挙げている。

## 変更履歴

- 2026-12-26: 初回登録
