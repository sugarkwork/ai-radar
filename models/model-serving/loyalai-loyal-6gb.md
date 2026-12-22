---
name: "Loyal 6GB"
genre: "model-serving"
url: "https://huggingface.co/LoyalAI/loyal-6gb"
model: "LoyalAI/loyal-6gb"
license: "apache-2.0"
downloads: 340642
likes: 811
created: "2026-12-16"
updated: "2026-12-18"
flags: ["unverified"]
risk_notes: "BFCL・IFBench等のスコアはモデルカード掲載値で、独立検証や比較条件の詳細は確認できていない。投稿にあるApple Siliconでのmlx-lm実行はモデルカードで確認できず、公式のQuick startは指定コミットとパッチを適用したllama.cppを案内している。実行環境ごとの必要メモリや動作は未確認。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/TiagerBao/status/2135288419001794840"]
fetched_at: "2026-12-22T21:39:58Z"
---

# Loyal 6GB

## 出来ること

- Loyal AIのモデルカードは、Loyal 6GBを26.90Bパラメータ、262,144トークンのコンテキストを持つ三値量子化GGUFモデルとして説明し、思考とツール呼び出しに対応すると記載しています。BFCL v3 76.2、IFBench 75.9などのベンチマーク値も同カード掲載値です。これは配布者の報告であり、独立測定値ではありません。

## 目的・背景

- 配布者は、ローカルの個人アシスタント用途向けに、重みの大部分を-1、0、+1で表現してモデル一式を小さくしたと説明しています。モデルカードでは6.16 GBのGGUF、同じモデルの16-bit版として53.8 GBを挙げ、初回チェックポイントで学習継続中と明記しています。

## 収録ファイル

- 公式リポジトリにはloyal-6gb.gguf（6,163,839,520 bytes）、README.md、LICENSE、SHA256SUMS、runtime/llama-cpp-base-commit.txt、runtime/llama-cpp-explicit-post.patchが掲載されています。モデルカード記載のSHA-256はfd6c4ab8bad7bd626b70c14fe139818b2501c54ced96130672afc01aed8ec079です。

## 実行条件

- モデルカードのQuick startでは、指定されたllama.cppのコミットにruntimeパッチを適用してビルドする手順を掲載しています。CUDAビルド例はGGML_CUDA=ONとllama-serverを指定し、CPUの場合はそのオプションを外して--gpu-layers 0を使うよう記載。262KコンテキストではKVキャッシュが別途必要で、収まらない場合はctx-sizeを下げる案内があります。Apple Siliconでのmlx-lm実行条件はモデルカードで確認できませんでした。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載の例: `hf download LoyalAI/loyal-6gb --local-dir loyal-6gb`で取得し、llama.cppを複製後、`runtime/llama-cpp-base-commit.txt`記載のコミットへ切り替えて`runtime/llama-cpp-explicit-post.patch`を適用します。続いてCUDAを使う場合は`cmake -B build -DGGML_CUDA=ON && cmake --build build -j --target llama-server`でビルドし、カード記載のllama-serverコマンドでモデルを起動します。ツール呼び出し時の推奨設定としてpresence penalty 1.5、temperature 1.0、top-p 0.95、top-k 20、min-p 0が提示されています。これらは配布者の推奨・報告で、ここでは動作を実測していません。

## 変更履歴

- 2026-12-22: 初回登録
