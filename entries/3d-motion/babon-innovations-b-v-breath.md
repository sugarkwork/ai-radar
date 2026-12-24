---
name: "BREATH"
genre: "3d-motion"
url: "https://github.com/Babon-Innovations-b-v/breath"
repo: "Babon-Innovations-b-v/breath"
license: "MIT"
stars: 8
language: "Python"
created: "2026-12-07"
updated: "2026-12-12"
forks: 1
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 3644
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明と動画への案内は確認できましたが、実機での再現性・出力品質は独立確認していません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/tokufxug/status/2135907397655023998"]
fetched_at: "2026-12-24T17:20:14.999521+00:00"
---

# BREATH

## 出来ること

- READMEによると、1枚の写真から人物の身体・肌・顔・髪を作り、服を縫製・ドレープし、靴を合わせ、歩行用にリグ設定するパイプラインです。編集可能な状態でプレーンファイルとして保持すると説明されています。Blender Cyclesで人物の歩行を描画し、同じ動きをMOTORの骨格・筋肉表示へ切り替える例も掲載されています。これらはREADMEの説明であり、出力品質や再現性は独立確認していません。

## 目的・背景

- BREATHはSCOREの人物制作パイプラインで、READMEではSCOREがBREATHを固定して利用し、皮膚下の骨・筋肉にはMOTORを使うと説明されています。

## 依存関係

- READMEに記載された関連プロジェクトはSCOREとMOTORです。実行時依存パッケージの一覧は、提示されたREADME本文には記載されていません。

## 実行条件

- READMEに記載された実行コマンドは `uv sync` と `make tests` です。対応OSや追加の実行条件は提示されたREADME本文から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得した後、README記載の `uv sync` を実行し、続けて `make tests` を実行します。

## 変更履歴

- 2026-12-24: 初回登録
