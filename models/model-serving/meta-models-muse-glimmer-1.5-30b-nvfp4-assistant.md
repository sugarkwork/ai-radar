---
name: "Muse Glimmer 1.5 30B NVFP4 assistant（DFlash 2 drafter）"
genre: "model-serving"
url: "https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4-assistant"
model: "meta-models/Muse-Glimmer-1.5-30B-NVFP4-assistant"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "512K contextの指定と画像入力の実用性は投稿者の説明で、個別環境での再現は未確認。Basalt v0.10.0の作者はMuse Glimmer 1.5で最大1,048,576 tokensおよび画像・動画対応を記載しているが、実行環境や設定による制限は別途確認が必要。"
downloads: 4333
likes: 10
created: "2026-12-10"
updated: "2026-12-18"
type: "model"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/rS_alonewolf/status/2134573905822241129"]
fetched_at: "2026-12-21T04:09:37+00:00"
---

# Muse Glimmer 1.5 30B NVFP4 assistant（DFlash 2 drafter）

## 出来ること

- MetaのMuse Glimmer 1.5 30B向けDFlash-2 drafter。Basalt作者のv0.10.0リリース説明では、NVFP4の本体モデルとdrafterを含むパックをBasaltで実行でき、画像・動画入力にも対応するとしている。これは作者の説明であり、この候補環境での実測ではない。

## 目的・背景

- 投稿者は、Meta公式のNVFP4本体モデルとこのassistantモデルをBasalt用にまとめ、先読みデコードを使う手順を紹介している。

## 収録ファイル

- 公式モデルカードはDFlash-2 drafter headsをリリース成果物として記載。投稿者の手順では本体モデルと本assistantモデルをBasaltの変換ツールに渡す。

## 実行条件

- 投稿者の記載はBasalt 0.10.0、`tools/convert/convert.py`、`basalt serve`を使用。Basalt v0.10.0の作者はMuse Glimmer 1.5の実行に対応すると説明している。GPU、メモリなどの個別要件はこの投稿では明記されていない。

対応言語: MetaはMuse Glimmer 1.5の多言語ベンチマークを掲載し、強くサポートされる言語以外では性能が低下する可能性を述べるが、対応言語の完全な一覧はこの確認範囲で特定できない。（出典: https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4-assistant）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 投稿者の手順: 本体NVFP4モデルと本モデルを取得し、Basaltソースの`tools/convert/convert.py`で`.basalt`へ変換する。`--checkpoint`に本体、`--drafter`に本モデルを指定し、投稿者はNVFP4重みをそのまま格納するため追加量子化は不要と説明。続いて`basalt serve`で起動し、投稿者の例では`--max-context 524288`と`--vision dynamic`を指定する。手順は投稿者の説明であり、環境ごとの再現は未確認。

## 変更履歴

- 2026-12-21: 初回登録
