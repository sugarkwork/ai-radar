---
name: "Shot Reader 8B"
genre: "3d-motion"
url: "https://huggingface.co/voyager-so/shot-reader-8b"
model: "voyager-so/shot-reader-8b"
license: "apache-2.0"
downloads: 953
likes: 56
created: "2026-11-19"
updated: "2026-11-22"
flags: ["unverified"]
risk_notes: "位置推定は実写で通常数メートル程度ずれ、イベントと経路は弱い項目と作者が説明している。速度やベンチマーク値は作者の掲載値で、独立検証済みの結果ではない。"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/aiaicreate/status/2123734715148714145"]
fetched_at: "2026-12-25T19:38:19Z"
---

# Shot Reader 8B

## 出来ること

- 動画の1ショットを入力し、カメラの高さ・角度・レンズ・動き、被写体の位置や動き、周囲のセット情報をJSONのショットシートとして出力する。3DツールやコーディングエージェントでBlenderシーンを組み立てるための情報として利用できる。

## 目的・背景

- 参照映像からショットの構図やカメラ情報を推定し、プリビズやシーン構築に使える編集可能な指示へ変換することを目的とする。ベンチマークや速度の数値はモデルカード上の作者報告として扱う。

## 収録ファイル

- モデル重み、LoRAアダプター、推論スクリプト shot_reader.py、schema.md、README.md、設定・トークナイザ関連ファイルが掲載されている。

## 実行条件

- 作者のローカル実行手順ではtorch、transformers 4.57以上、Pillow、huggingface_hub、およびPATH上のffmpegを使用する。4bit実行にはbitsandbytesが必要。作者は16GB RTX 5080での実行例を掲載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの手順に従ってshot_reader.pyとschema.mdを取得し、`python shot_reader.py clip.mp4`を実行する。必要に応じて`--subject "P01: person (説明)"`のように対象IDと説明を指定する。入力は連続した1ショット単位で、カットを含む動画は先にショットごとに分ける。

## 変更履歴

- 2026-12-25: 初回登録
