---
name: "Qwen4-35B-A3B Phone"
genre: "model-serving"
url: "https://huggingface.co/off-grid-ai/qwen4-35b-a3b-phone"
model: "off-grid-ai/qwen4-35b-a3b-phone"
license: "apache-2.0"
downloads: 6755
likes: 12
created: "2026-12-13"
updated: "2026-12-14"
flags: ["unverified"]
risk_notes: "性能値は作者側の報告で、こちらでは実機再現していない。Hugging Faceモデルカードは4 experts・コード11.9 tok/sと記載する一方、リンクされた公式GitHub READMEは8 expertsを既定値として7.7–8.8 tok/s、4 experts時を10.7–11.3 tok/sとしているため、数値と設定は参照資料ごとに区別する。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/crazyMLguy/status/2135173036416606418"]
fetched_at: "2026-12-22T01:19:29.743419+00:00"
---

# Qwen4-35B-A3B Phone

## 出来ること

- 作者のモデルカードでは、Qwen4-35B-A3Bを2-bit量子化したAndroid端末向け構成として、端末内での文章・コード生成を説明している。画像入力にも対応すると記載されている。配布ファイルは約24 GB。性能値は作者側の報告であり、独立実測ではない。

## 目的・背景

- 作者は、root化したAndroid端末上でモデルをローカル実行し、クラウドやサブスクリプションに依存しない利用を目的としている。作者の説明では、頻出expertをRAMに保持し、残りをストレージから読み込むほか、speculative decodingを用いる。

## 収録ファイル

- モデルカードのファイル一覧には、trunk-slim.gguf、qwen4-experts-nvq2-v3hi.nvq、router-e256.gguf、複数の補助GGUF・バイナリ、画像用mmproj-qwen4.ggufとnordvis-androidがある。配布ページ上の合計サイズは24.5 GB。

## 実行条件

- 作者のモデルカードは、2019年頃以降のroot化済みAndroid端末、ARMv8.2 dot-product対応、約30 GBの空き容量を要件として挙げる。OnePlus Nord AC2001（Snapdragon 765G、12 GB RAM）での値として、同カードはRAM使用量7.9 GBを報告する。GitHub READMEは10 GB以上のRAMを推奨し、Nordの数値には12 GBとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの手順では、公式GitHubのqwen4-phoneリポジトリをcoding agentで開き、端末を接続して「This is my phone. Get Qwen4 running on it.」と依頼する。READMEによれば、agentが端末の確認、モデル一式の取得と検証、RAMに応じた設定、チャットサーバー起動を行う。作者のREADME記載ではroot化・bootloader解除が必要となる場合があり、解除時に端末が消去される。

## 変更履歴

- 2026-12-22: 初回登録
