---
name: "Inkworks"
genre: "3d-motion"
url: "https://github.com/Moh4696/inkworks-skill"
repo: "Moh4696/inkworks-skill"
license: "MIT"
stars: 1189
language: "JavaScript"
created: "2026-11-25"
updated: "2026-11-25"
forks: 148
open_issues: 5
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 3499
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2133189183967527219"]
fetched_at: "2026-12-26T07:12:14.547345+00:00"
---

# Inkworks

## 出来ること

- 作者のREADMEによると、コーディングエージェントに機械の仕組みを説明するインタラクティブな3Dページを作らせるためのスキル。three.jsのプリミティブで機構を組み立て、機構の動きを単一の駆動角に基づく関数で定義する設計を説明している。ページには一時停止、位相ごとのステップ、サイクルチャートのスクラブ、カメラのオービット等を備えるとされる。READMEにはエンジンと自転車用ポンプの作例が掲載されている。

## 目的・背景

- 作者は、機械の動作をゆっくり追える工学製図風のインタラクティブな説明ページを、コーディングエージェントで作成する用途を示している。機構の形状・運動学・位相名・説明・ラベル・読み取り値・カメラ設定などを1つの機構ファイルにまとめる構成。

## 依存関係

- READMEの導入手順はNode.js 22.20以降の`npx skills` CLIを使う方法。ツールの利用には`requirements.txt`のPython依存関係とPlaywright WebKitが必要で、動画クリップの作成にはffmpegも必要と記載されている。

## 実行条件

- READMEにある基本手順は、リポジトリをcloneし、`skills/inkworks`で`python3 kit/serve.py 9081`を実行する方法。新規プロジェクトは`python3 scripts/new_project.py`で作成できる。Codexを含む複数のエージェントへの導入方法が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills add Moh4696/inkworks-skill`でスキルを導入し、新しいエージェントセッションを開始する。
2. エージェントに「車のエンジンの仕組みを示すインタラクティブな3Dページ」など、作りたい機構を依頼する。
3. ローカルで試す場合はリポジトリをcloneし、`skills/inkworks`で`python3 kit/serve.py 9081`を実行する。新規機構のひな形は`python3 scripts/new_project.py ~/how-a-lock-works --name lock --from starter --layout figure`で作成できる。

## 変更履歴

- 2026-12-26: 初回登録
