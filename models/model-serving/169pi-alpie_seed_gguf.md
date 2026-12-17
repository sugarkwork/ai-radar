---
name: "Alpie Seed 9B GGUF"
genre: "model-serving"
url: "https://huggingface.co/169Pi/Alpie_Seed_GGUF"
model: "169Pi/Alpie_Seed_GGUF"
license: "apache-2.0"
downloads: 2693
likes: 32
created: "2026-11-04"
updated: "2026-12-16"
flags: ["unverified"]
risk_notes: "投稿文はiPhoneを含む各種端末で動くと述べるが、特定端末での動作条件や性能を一般化できる独立検証は確認していない。公式ページもモバイル性能はメモリ、推論バックエンド、熱制約に依存すると説明している。GGUF READMEの対応自然言語と日本語対応は確認できず、不明。"
type: "model"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/169Pi_ai/status/2133214493975220466"]
fetched_at: "2026-12-17T08:22:00Z"
---

# Alpie Seed 9B GGUF

## 出来ること

- 169Piの配布ページでは、Alpie Seedを9BパラメータのGGUFモデルとして掲載し、Q2_K・Q3_K_M・Q4_K_MとIQ1_Mの量子化ファイルを案内している。配布者の説明では、互換性のある実行環境でローカル推論ができ、画像入力には対応するマルチモーダル実行環境とvision projectorが必要。量子化による品質変化、性能のハードウェア・ランタイム依存、長文脈利用のメモリ依存も記載されている。

## 目的・背景

- 公式モデルカードは、ローカルでの実験・研究、オフライン利用、コーディングや推論の補助、マルチモーダルアプリ開発を用途として挙げている。投稿者は端末内で動かし、通信せずに利用できることを訴求している。これらは配布者・投稿者の説明であり、全端末での動作やプライバシー効果を独立に実測した結果ではない。

## 収録ファイル

- 公式モデルページの表示では、IQ1_M 3.02 GB、Q2_K 3.83 GB、Q3_K_M 4.62 GB、Q4_K_M 5.63 GB。投稿文の1-bit・2-bit・3-bit・4-bitの容量表示とおおむね対応する。容量はページ記載値。

## 実行条件

- 公式手順はHugging Face CLIとllama.cppを使う方法を掲載し、macOS・Linux向けインストール例、WindowsのWinGet例、ソースビルド例を示す。利用可能なメモリと実行環境が必要で、性能はハードウェアとランタイム設定に依存する。画像入力は互換性のあるマルチモーダル版と対応するvision projectorが必要。ページ記載のネイティブコンテキスト長は262Kだが、実際に使える長さはランタイム対応・設定・メモリに依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式クイックスタートの例：`pip install -U huggingface_hub`、続けて `hf download 169Pi/Alpie_Seed_GGUF --local-dir ./Alpie_Seed_GGUF` で取得し、保存先で利用可能なGGUFを選ぶ。llama.cppを導入後、`llama-cli -m ./your-selected-model.gguf -p "Explain the difference between supervised fine-tuning and reinforcement learning." -n 256` で生成、または `llama-cli -m ./your-selected-model.gguf -cnv` で対話する。実際のファイル名に置き換える。これは公式ページ掲載の手順で、ここでは実行していない。

## 変更履歴

- 2026-12-17: 初回登録
