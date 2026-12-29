---
name: "NatuPy"
genre: "3d-motion"
url: "https://github.com/mino-minomushi/NatuPy"
repo: "mino-minomushi/NatuPy"
stars: 113
forks: 9
open_issues: 0
size_kb: 10382
language: "Python"
created: "2026-12-29"
updated: "2026-12-29"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/studio_yebisu/status/2137864142757531651"]
fetched_at: "2026-12-29T16:14:44.133646+00:00"
---

# NatuPy

## 出来ること

- 胸部の動きを入力し、乳房表面の19点の変位を計算する。左右別のモデルを使い、9種類の体積と4種類の条件を選べる。揺れの大きさや減衰を調整するパラメータもある。

## 目的・背景

- 有限変形FEMに基づく軽量な式で、3Dアバターの動きを扱うための実験的なライブラリ。作者による比較対象はFEMであり、実際の人の測定値ではない。医療上の判断や衣服の性能の主張には使わないようREADMEに記載されている。

## 依存関係

- READMEによると、ライブラリ本体はPython標準ライブラリのみを使用する。

## 実行条件

- Python 3.9以降。成人の体を対象とし、コンストラクタにadult=Trueが必要。作者は成人キャラクターにのみ適用するよう求めている。入力は60 fps以上が推奨される。スポーツブラ条件の結果はまだ信頼できず、腕を上げる動作や接触、横たわる姿勢などはモデル化されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、`pip install git+https://github.com/mino-minomushi/NatuPy`で導入する。胸部の位置・回転から`drive_from_poses`で入力を作り、`SwayModel(400, "sports", adult=True, side="L")`を生成して、各フレームで`model.step`を呼び出す。リポジトリのサンプルを実行する場合は、クローン後に`pip install .`を実行し、`python examples/character.py`を使う。

## 変更履歴

- 2026-12-29: 初回登録
