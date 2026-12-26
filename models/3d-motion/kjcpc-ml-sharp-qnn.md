---
name: "SHARP QNN"
genre: "3d-motion"
url: "https://huggingface.co/kjcpc/ML-Sharp-QNN"
model: "kjcpc/ML-Sharp-QNN"
license: "apple-amlr"
downloads: 0
likes: 2
created: "2026-08-15"
updated: "2026-09-25"
flags: ["unverified"]
risk_notes: "Hugging Faceのライセンス表示は apple-amlr。GitHub READMEはアプリ本体をGPL-3.0、Apple SHARPをAML-Rとして記載しているため、モデル重みの再配布・商用利用条件は各ライセンスの適用範囲を確認すること。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132815441722487152"]
fetched_at: "2026-12-26T09:52:52.900559+00:00"
---

# SHARP QNN

## 出来ること

- Android上で単一画像から3D Gaussian Splatを推定し、PLY形式で出力するためのSHARP QNNモデル群。配布ページでは、Snapdragon端末のHexagon Tensor Processor（HTP）を使ったオンデバイス推論を説明している。

## 目的・背景

- Apple SHARPをQualcomm QNN向けに変換し、Snapdragon搭載Android端末で利用する構成。モデル推論はHTP、画像前処理・パッチ分割と統合・Gaussian構築・PLY出力などの非ニューラルネット部分はCPU上で実行すると説明されている。

## 収録ファイル

- `dlc/w8a16/` に5つのQNN DLCモデル（`pe.dlc`、`ie.dlc`、`rest_a.dlc`、`rest_b.dlc`、`rest_c.dlc`）。同じ精度バリアントの5ファイルを揃えて使う。

## 実行条件

- Android 12以降、ARM64、Snapdragon 8 Gen 2以降（HTP V73+）。READMEではSnapdragon 8 Elite（HTP V79）でテストしたと記載。約8 GB RAMを推奨し、REST推論時のメモリ使用量は約2 GBとする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- `dlc/w8a16/` から5つのDLCを取得してアプリのモデルディレクトリ内の `dlc/` に配置し、Models画面で取り込む。初回利用時に端末固有のHTP Context Binaryへコンパイルされる。アプリUIから各DLCを選んで取り込む方法も記載されている。

## 変更履歴

- 2026-12-26: 初回登録
