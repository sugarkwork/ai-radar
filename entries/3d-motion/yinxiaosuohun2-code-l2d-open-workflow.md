---
name: "L2D Open Workflow"
genre: "3d-motion"
url: "https://github.com/yinxiaosuohun2-code/L2D-Open-Workflow"
repo: "yinxiaosuohun2-code/L2D-Open-Workflow"
license: "MIT"
stars: 46
language: "TypeScript"
created: "2026-12-11"
updated: "2026-12-12"
forks: 4
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 47358
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/dextune/status/2132052914700955836"]
fetched_at: "2026-12-27T01:28:58.590313+00:00"
---

# L2D Open Workflow

## 出来ること

- ブラウザー上で立ち絵の表情や頭部連動を調整し、キャラクターの骨格バインド、ウェイト調整、キーフレーム作成ができるとREADMEに記載。分層シーンの視差カメラも扱い、付属の鲸魚娘、木棍哥布林、海崖城堡の寝室サンプルを開いて編集できる。

## 目的・背景

- 立ち絵のパーツや骨格を調整し、分層シーンの視差ショットを作るブラウザー作業環境。READMEには、制作前に透明レイヤーを元画像へ重ねて輪郭を確認する手順がある。

## 依存関係

- Windowsの配布版はPython 3.11以降とWebGL2対応ブラウザーが必要。ソースから起動する場合はNode.js 22.12以降とnpmが必要で、初回の依存関係インストールにはネット接続が必要。画像処理機能にはPythonのrequirements.txt記載依存が必要。動画書き出しにはFFmpeg、骨格シーンと連番画像の書き出しにはGodot 4.7が必要とREADMEに記載。

## 実行条件

- WindowsはReleasesからv1.1.1のzipを取得して書き込み可能な場所へ展開し、Start-L2D-Workbench.cmdを実行する。配布ビルドではサンプルを開くためのNode.js導入や依存ダウンロードは不要。macOS/Linuxは展開先でpython3 workbench/server.py --launchを実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsではPython 3.11以降とWebGL2対応ブラウザーを用意し、README記載のReleases zipを展開してStart-L2D-Workbench.cmdを起動。ブラウザーで鲸魚娘カードの「打开立绘」を選ぶ。自分の立ち絵は、透明レイヤーを元画像へ重ねて輪郭を確認してから取り込み、骨格をバインドしてウェイトを調整する。

## 変更履歴

- 2026-12-27: 初回登録
