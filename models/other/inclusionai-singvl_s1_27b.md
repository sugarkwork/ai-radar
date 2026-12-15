---
name: "SingVL S1 27B"
genre: "other"
url: "https://huggingface.co/inclusionAI/SingVL_S1_27B"
model: "inclusionAI/SingVL_S1_27B"
license: "apache-2.0"
created: "2026-12-01"
updated: "2026-12-10"
downloads: 1834
likes: 5
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/jun1228909/status/2131039863537553760"]
fetched_at: "2026-12-15T07:27:15Z"
---

# SingVL S1 27B

## 出来ること

- 配布者のモデルカードによると、Qwen3.5-27Bを基にしたマルチモーダル意思決定モデル。テキストまたはJSONと最大4枚の画像について名前付き質問に回答する。choiceは候補ごとの確率、noulはyes/no命題が真である確率を返し、scoreは低から高に並べた2〜10段階について各段階の確率と期待値を返す。

## 目的・背景

- モデルカードでは、各質問を完全なプロンプトとして扱い、入力末尾の位置で候補ラベルをスコア化すると説明している。双方向full attentionと因果的Gated DeltaNet（GDN）を使用するとの記載。公開Decision Indexの数値は配布者による評価報告であり、独立検証や実利用での効果を示すものではない。

## 収録ファイル

- モデルカード記載の配布形式はSafetensors、テンソル型はBF16、モデルサイズは28B params。ダウンロード例は `hf download inclusionAI/SingVL_S1_27B --local-dir ./singvl-s1-27b`。

## 実行条件

- モデルカードはPython 3.12、ハードウェアに適合するPyTorchおよびtorchvisionを案内し、短い例でも少なくとも80GBのメモリを持つアクセラレータを推奨している。長いプロンプトには追加メモリが必要。BF16チェックポイント全体を1デバイスにロードする例である。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式例の手順は `hf download inclusionAI/SingVL_S1_27B --local-dir ./singvl-s1-27b`、`cd singvl-s1-27b/inference`、`python -m pip install -r requirements.txt`。Pythonでは `from model import SingVLS1` とし、`SingVLS1("..", device="cuda:0", image_max_pixels=2359296)` でロード後、`predict(state=..., questions=...)` を呼ぶ。画像は `images=[...]` で渡し、明示的な `<image>` マーカーを使う場合は画像リストと同じ順で1枚につき1つ置く。HTTP API例では `python serve.py --model .. --port 8173 --image-root ./examples` で起動し、同一マシンから `POST http://127.0.0.1:8173/v1/systemone` に質問を送る。CLI例は `python infer.py --model .. --request examples/text.json` で、画像入力時は `--image` を指定する形式。これらはモデルカードに記載された手順であり、実行確認はしていない。

## 変更履歴

- 2026-12-15: 初回登録
