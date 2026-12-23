---
name: "comfy-sprite-lab"
genre: "image-gen"
url: "https://github.com/themessie/comfy-sprite-lab"
repo: "themessie/comfy-sprite-lab"
license: "unknown"
stars: 9
language: "Python"
created: "2026-11-01"
updated: "2026-11-17"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 12
size_kb: 9079
archived: false
flags: ["unverified"]
risk_notes: "リポジトリ自体のライセンスは確認できていない。READMEはWanルートのモデルをApache-2.0と記載し、H3ルートについては特定地域で出力を表示できないライセンス制限を説明している。利用時は各モデルのライセンスを確認すること。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2135540902068388100"]
fetched_at: "2026-12-23T04:35:33.312173+00:00"
---

# comfy-sprite-lab

## 出来ること

- キャラクターデザインから、48×64ピクセル・4方向のRPG歩行スプライトシートを作るComfyUIパイプライン。READMEによるとWanルートではQwen-Image 2.1で立ち絵を用意し、Wan 2.2で方向ごとの歩行クリップを生成した後、縮小・シート処理・クリーンアップを行う。PNGシートに加え、任意工程でAseprite形式のアニメーションJSONなどを出力できる。

## 目的・背景

- 小さいスプライトでも顔や服を読み取りやすくし、方向ごとの歩行アニメーションを作ることを目的とする。作者は、細部の多いデザインより、太い輪郭・平坦な色・大きな形を使うデザインの方が48×64で見やすいと説明している。これはREADME中の作者による評価で、独立検証ではない。

## 依存関係

- README記載のWanルートはComfyUI、Qwen-Image 2.1、Wan 2.2を使用する。ピクセル単位の修正と追加出力には任意で`sheet_to_pxl.py`とpxlを使う。モデルや追加ツールの利用条件はそれぞれのライセンスを確認する。

## 実行条件

- READMEの例では、Wan生成に12 GBのGPUカードで方向ごとに約3分と記載されている。これは作者の記載で、環境を独立に確認した値ではない。例では`SPRITE_FORGE_CHARACTER`環境変数とPythonスクリプトを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載例：`export SPRITE_FORGE_CHARACTER=mara`を設定し、`python make_design_sheet.py Women01 --style simple --seeds 1,2,3,4`でデザインシートを作成。`characters/mara.json`の`design_sheet`を設定してから、`python gen_wan_walk.py mara_walk --seed 2`、`python sheet_post.py mara_walk --stand --colors 32 --out mara_walk_rpg`、`python sheet_cleanup.py mara_walk_rpg mara_final --thin --orphans --silhouette --headlock --selout`を実行する。コマンド例はREADMEの記載であり、ここでは実行確認していない。

## 変更履歴

- 2026-12-23: 初回登録
