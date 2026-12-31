---
name: "ShapeWright"
genre: "coding-agent"
url: "https://github.com/billtruong003/ShapeWright"
repo: "billtruong003/ShapeWright"
stars: 9
forks: 1
open_issues: 0
size_kb: 152109
language: "Python"
created: "2026-09-29"
updated: "2026-10-06"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 29
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2138606095723807211"]
fetched_at: "2026-12-31T19:27:07.776313+00:00"
---

# ShapeWright

## 出来ること

- 名前付きパーツ、パラメーター、設計チェックを記述したYAMLからメッシュを生成し、8層の検証、検査シートの作成、GLB出力を行う。READMEには、低ポリの小物・モジュラーキット、手続き型マテリアルのアトラス化、キャラクター向け機能などが記載されている。Blenderなし、GPUなし、ディスプレイなしで動作するとREADMEは説明している。

## 目的・背景

- 3Dゲームアセットをソースファイルとして記述し、変更・検証・再構築できるようにするツール。READMEは、人間キャラクターや彫刻的な細部を苦手な用途として挙げている。

## 依存関係

- Python 3.10以上。READMEによると、実行時依存関係は寛容なライセンスのwheelで提供される。GLB出力時にKhronos glTF Validatorを使う場合は、任意でNode.js依存関係をインストールする。

## 実行条件

- READMEのバッジではLinuxとWindowsに対応。GPU、画面表示、Blenderは不要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`pip install "git+https://github.com/billtruong003/ShapeWright"` で導入し、`sw init my_assets` でプロジェクトを作成。`sw brief` でアセット案を指定し、`sw new my_barrel --from barrel` で例を元に作成、`sw review my_barrel` で検証と検査シートを確認する。その後 `sw set my_barrel height=0.93` でパラメーターを変更し、`sw export my_barrel --target godot` でGLBを出力する。

## 変更履歴

- 2026-12-31: 初回登録
