---
name: "Nostos"
genre: "video-gen"
url: "https://huggingface.co/laputazz/nostos"
model: "laputazz/nostos"
license: "apache-2.0"
downloads: 73
likes: 1
created: "2026-12-02"
updated: "2026-12-17"
flags: ["unverified"]
risk_notes: "推論フロントエンドには別配布のDepth Anything 3が必要で、モデルカードではCC BY-NC 4.0（非商用）とされている。この制約は同モデルを実行するパイプラインにも適用される。Windows版は量子化ビルドであり、論文の結果とは別の構成。ベンチマーク値とWindows版の速度・必要VRAMは作者側の記載で、独立実測ではない。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131433837590913054"]
fetched_at: "2026-12-27T16:12:10Z"
---

# Nostos

## 出来ること

- Hy-Nomasの動画生成に、過去の視点を現在のカメラへ投影して参照するreaderを追加するモデル重み。論文は、静的な背景の再訪時の整合性を高めつつ、人物や車などの動体を過去位置に固定しにくくする設計を説明している。

## 目的・背景

- 動画ワールドモデルでは、カメラが場所を離れて戻ったときに背景が変わることがある。Nostosは過去の視点を現在視点へ再投影し、ノイズの大きい初期デノイズ段階でレイアウト形成を補助する方式。効果値は論文記載のベンチマーク結果であり、独立実測ではない。

## 収録ファイル

- Hugging Faceのモデルページには、FP32のreader重み nostos_reader.safetensors（39.5 MB）と、reader設定および論文の推論設定を含む config.json が掲載されている。readerは9,867,033パラメータと記載。

## 実行条件

- 論文設定の推論にはHy-NomasとDepth Anything 3が別途必要。モデルページの記載では、Hy-NomasはApache-2.0、Depth Anything 3の指定モデルはCC BY-NC 4.0。Depth Anything 3の非商用制限は、それを実行するパイプラインにも適用される。Hy-Nomasのlifelong KV cacheを保持する構成では、6セグメントのピークGPUメモリは74.4 GBとされる。公式プロジェクトページは、量子化Windows 11版についてNVIDIA GPU、640×352で16 GB、1280×704で24 GBを案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルページに記載された論文設定では、Hy-Nomasの8-step Euler solver（shift 5.0）を使用し、readerは最初の4ステップで条件付け、残り4ステップは凍結DiT単独で実行する。最後の4ステップでは8×8ブロック平均のtone holdを適用する。推論コードはモデルページで公開予定とされており、ここでは実行手順を確認できていない。

## 変更履歴

- 2026-12-27: 初回登録
