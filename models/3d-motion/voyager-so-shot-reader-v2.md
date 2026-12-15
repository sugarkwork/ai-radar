---
name: "Shot Reader v2"
genre: "3d-motion"
url: "https://huggingface.co/voyager-so/shot-reader-v2"
model: "voyager-so/shot-reader-v2"
license: "apache-2.0"
downloads: 377
likes: 12
created: "2026-11-22"
updated: "2026-11-22"
flags: ["unverified"]
risk_notes: "精度の数値はモデル提供者が記載した評価で、独立検証ではない。カード記載の比較は正解が既知の合成テストショット等を使った条件であり、実写のレンズズームには正解データがないと説明されている。位置は単眼推定で通常数メートルの誤差があり、入力は連続した1ショット単位。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/Machinedelusion/status/2124951870032798187"]
fetched_at: "2026-12-15T08:42:29Z"
---

# Shot Reader v2

## 出来ること

- 1本の連続した動画ショットを解析し、カメラの高さ・角度・レンズ・移動、手持ち撮影かどうか、人物等の位置や動き、背景セットをJSONのショットシートとして出力する。キャプション、検索タグ、信頼度も含む。モデルカードはBlender等で再構築可能な形式と説明しているが、再構築の品質を保証するものではない。

## 目的・背景

- モデルカードは、画面上で似て見えるレンズズームとカメラのドリー移動を区別することを主な用途として説明し、v2ではカメラ本体の移動とレンズズームを別フィールドにしたと記載している。精度比較や効果は提供者による報告。実写映像のレンズには正解データがない場合があり、合成テストでの数値を実写性能の独立確認とみなすことはできない。

## 収録ファイル

- モデルカードのファイル一覧にはBF16の9Bモデル重み（複数のsafetensors shard）、shot_reader.py、設定ファイル、cal.json、LICENSE等が掲載されている。

## 実行条件

- モデルカード掲載のローカル手順は、Python環境でtorch、transformers（5.2以上）、pillow、numpy、opencv-python-headless、huggingface_hubを導入し、PATH上にffmpegを用意する。初回実行時に重み約18 GBをダウンロードすると説明されている。通常版は9BのBF16モデルで、VRAM要件の具体値はこのモデルのカードでは明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのQuick startに従い、依存関係を導入して `hf download voyager-so/shot-reader-v2 shot_reader.py --local-dir .` を実行し、続けて `python shot_reader.py clip.mp4 --subject "P01: person (woman in a red coat)"` のように入力動画と任意の被写体ID・説明を渡す。入力は1つの連続ショット。長い動画の一部を指定する例は `--start 12.0 --end 16.5`。小さなGPU向けの `--load-in-4bit` はbitsandbytesが必要で、提供者のテストではカメラ精度が6〜10ポイント下がるとされる。以下はモデルカード記載の手順であり、この登録では実行確認していない。

## 変更履歴

- 2026-12-15: 初回登録
