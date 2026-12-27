---
name: "Paper Pop-up for Godot"
genre: "3d-motion"
url: "https://github.com/solshark/godot-paper-popup"
repo: "solshark/godot-paper-popup"
license: "MIT"
stars: 3
language: "GDScript"
created: "2026-12-07"
updated: "2026-12-07"
forks: 2
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 13122
archived: false
flags: ["unverified"]
risk_notes: "READMEの添付内容は「The heaviest settings are the 8192 di」で途切れており、続きの制約は確認できない。README記載ではGodot 4.7.2のエディタで再生済み、エクスポート済みビルドは未テスト。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131599928279576757"]
fetched_at: "2026-12-27T12:37:30.683186+00:00"
---

# Paper Pop-up for Godot

## 出来ること

- READMEによると、画像のアルファ輪郭から厚みのあるカードメッシュを生成し、紙面上で折り上げるポップアップブック風の3D表現を作れる。カードの切断面、紙の繊維、紙の反射を想定したライティング、チルトシフト風のぼかし、色調補正を含む。デモには暖色の紙ライティングとノワール照明の切替、実用灯のシーケンス、折りたたみ操作がある。

## 目的・背景

- 印刷画像を平面上の折りたたみカードとして扱い、照明・影・レンズ効果を組み合わせて小さな紙製ジオラマのような見た目を構成するプロジェクト。

## 依存関係

- Godot 4.7.2。READMEはForward+レンダラー、3D MSAA 4x、directional shadow size 8192を指定。紙繊維テクスチャにはambientCG Paper005（CC0）を使用と記載。

## 実行条件

- プロジェクトフォルダをGodot 4.7.2で開いてF5。READMEではForward+のみ対応とし、ソフト方向影・depth texture・MSAAが必要と説明。WebビルドはCompatibility rendererを使うため対象外。Mobile rendererとスマートフォンは未テスト。エディタ内で再生済みだが、エクスポートプリセットは同梱されず、エクスポートビルドは未テスト。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 自分のGodotプロジェクトへ `popup/` をコピーし、レンダラーをForward+、3D MSAAを4x、directional shadow sizeを8192に設定する。READMEの例では `PopupRig` を作成してカメラを有効化し、`PopupCardMesh.outline(image)` と `PopupCardMesh.build(...)` でカードを生成、`rig.card_material(PRINT)` を割り当てて `HingeSpring` を進める。自作画像は白い紙に平坦な光で描き、外側の白だけを透明化したクリーンなアルファ付きPNGにする。輪郭は閉じた単一形状にし、穴や極端に細い部分を避ける。GIMPの場合はアルファチャンネルを追加し、Fuzzy Selectで外側の白を選択して消去後PNGで出力する。

## 変更履歴

- 2026-12-27: 初回登録
