---
name: "ShapeKeyWrap"
genre: "3d-motion"
url: "https://github.com/MykytaPetrenko/ShapeKeyWrap"
flags: ["unverified"]
risk_notes: "READMEに対応するBlenderのバージョンや実行条件の記載はありません。動作・再現性は独立検証していません。"
repo: "MykytaPetrenko/ShapeKeyWrap"
stars: 127
forks: 8
open_issues: 2
size_kb: 125
language: "Python"
created: "2022-09-30"
updated: "2026-11-22"
archived: false
license: "GPL-3.0"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2134921817844285864"]
fetched_at: "2026-12-21T20:25:54.152361+00:00"
---

# ShapeKeyWrap

## 出来ること

- 公式READMEによると、ソースメッシュのシェイプキーを1つ以上のターゲットメッシュへ転送できます。全キーを転送するほか、リストで選択したキーだけを転送できます。転送キーをソース側の値とドライバーで連動させる機能、変形のないキーの削除、転送後のキーのスムージングも説明されています。

## 目的・背景

- 作者は、別の無料アドオンがうまく動作しない場合があるため、このアドオンを作成したとREADMEで説明しています。速くシンプルだという評価も作者の記述であり、独立した性能評価ではありません。

## 依存関係

- READMEには依存関係の記載がありません。

## 実行条件

- READMEの手順では、Blenderのオブジェクトモードでターゲットメッシュを選択し、ソースメッシュをアクティブにしてから、Nパネルの Tools > Shape Key Wrap を操作します。Blenderの対応バージョンはREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. オブジェクトモードにする。
2. ターゲットにするメッシュを1つ以上選択する。
3. ソースメッシュを最後に選択してアクティブにする。
4. Nパネルの Tools > Shape Key Wrap で転送対象を指定する。既定では全キーが対象で、「Transfer By The List」を有効にするとチェックしたキーだけが対象になる。
5. 「Transfer Shape Keys」をクリックする。
6. 必要に応じて転送パラメーターを調整する。「Replace Shapekeys」が有効で同名キーがある場合は置き換えられ、既存データを失う可能性があるとREADMEは注意しています。「Bind Values」はターゲットの値をソースの対応するキー値にドライバーで連動させます。
7. 任意で「Delete Empty」または「Corrective Smooth」を有効にする。

README記載の回避策: Surface Deformのバインドエラー時は、まずソースメッシュの「3つ以上の面に接続された辺」や凹面を確認します。Utilsパネルの「Check Edges (3+ linked faces)」「Check Faces (Concave)」で問題箇所を選択できます。作者は、モディファイアーを無効にする、または「Bind Noise」でごく小さいノイズを加える方法が解決する場合もあると記載しています。これらの効果は独立検証されていません。

## 変更履歴

- 2026-12-22: 初回登録
