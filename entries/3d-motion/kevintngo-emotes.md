---
name: "Emotes"
genre: "3d-motion"
url: "https://github.com/kevintngo/emotes"
repo: "kevintngo/emotes"
stars: 7
forks: 1
open_issues: 0
size_kb: 153364
language: "JavaScript"
created: "2026-12-20"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/nagi_aiwatch/status/2134563719460106269"]
fetched_at: "2026-12-21T06:56:53.484884+00:00"
---

# Emotes

## 出来ること

- READMEによると、24種のソロ演技と6組の同期演技を収録。ブラウザでのプレビュー、選択したアクションのGLB書き出し、Three.js・Blender・Unreal Engineでの利用に対応する。

## 目的・背景

- ゲームや3Dシーン向けのリアクションを確認し、既存キャラクターへリターゲットするためのモーション素材集。READMEでは60 fps、指の個別トラック、53関節のリグを説明している。

## 依存関係

- オフライン閲覧にはWebGL 2対応ブラウザが必要。Three.jsデモはNode.js 22.18以降とnpmを使用。独自シーンへの組み込みではthreeとthree/addonsを使用する。

## 実行条件

- README指定のバージョンはBlender 5.2、Unreal Engine 5.9。UnrealプロジェクトではConfigとContentを同じ構成で保持する。再配布時はMITライセンスを同梱する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを取得し、ZIPの場合は展開する。
2. WebGL 2対応ブラウザでEmotes.htmlを開く。
3. Browseで演技を選択。ドラッグで視点を回し、Pで小物を切り替える。
4. 必要ならSave GLBで選択したアクションを保存する。

## 変更履歴

- 2026-12-22: 初回登録
