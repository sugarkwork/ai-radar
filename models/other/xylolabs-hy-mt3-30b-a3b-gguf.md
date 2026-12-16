---
name: "Hy-MT3-30B-A3B GGUF"
genre: "other"
url: "https://huggingface.co/Xylolabs/Hy-MT3-30B-A3B-GGUF"
model: "Xylolabs/Hy-MT3-30B-A3B-GGUF"
license: "apache-2.0"
downloads: 15638
likes: 1
created: "2026-11-26"
updated: "2026-12-16"
flags: ["unverified"]
risk_notes: "48GBで16Kコンテキストを運用できるという投稿の見積もりは、配布元資料では確認できず、実測も未確認。"
type: "model"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/ren_ai_coach/status/2132962692574982226"]
fetched_at: "2026-12-16T18:41:13Z"
---

# Hy-MT3-30B-A3B GGUF

## 出来ること

- Tencent Hy-MT3-30B-A3BをGGUF形式で量子化したファイルを、CUDA・Metal・CPU向けのllama.cppで利用できる。配布者のページには複数の量子化版とファイルサイズが掲載されている。

## 目的・背景

- TencentのHy-MT3は多言語翻訳モデルの系列。Tencentの公式READMEはHy-MT3が102言語をサポートすると説明している。配布者はQ8_0について29.50GBと記載し、2026-12-08の更新で量子化ファイルを更新したとしている。

## 収録ファイル

- 配布者の記載: Q8_0 29.50GB、Q6_K 25.11GB、Q5_K_M 21.96GB、Q4_K_M 18.98GB、Q4_K_S 17.25GB、IQ4_XS 16.91GB、Q3_K_M 15.33GB、Q2_K 12.10GB、imatrix 240.99MB。ライセンスはApache-2.0と記載。

## 実行条件

- 配布者はllama.cppのコミット5a09582d80600fb5b0a8966e870061bddc8a3732以降を指定し、CUDA有効でのビルド例を掲載している。実行例はQ4_K_M、コンテキスト長8192、GPUレイヤー数99。GPUメモリの必要量や48GBでの16K運用は、当該資料では確定できない。

対応言語: Tencent公式READMEはHy-MT3が102言語をサポートすると記載。これはモデル系列の説明であり、このGGUF量子化版での全言語の個別動作は独立検証していない。（出典: https://github.com/Tencent-Hunyuan/Hy-MT3）
日本語対応: Tencent公式READMEの対応言語一覧にJapanese (ja)を記載している。Hy-MT3系列の記載であり、このGGUF配布版での実機確認ではない。（出典: https://github.com/Tencent-Hunyuan/Hy-MT3）

## 使い方

- 配布者掲載のCUDA向け例: `git clone https://github.com/ggml-org/llama.cpp && cd llama.cpp`、`git checkout 5a09582d80600fb5b0a8966e870061bddc8a3732`、`cmake -B build -DCMAKE_BUILD_TYPE=Release -DGGML_CUDA=ON`、`cmake --build build -j --target llama-server llama-completion`を実行する。続けて`hf download Xylolabs/Hy-MT3-30B-A3B-GGUF Hy-MT3-30B-A3B-Q4_K_M.gguf --local-dir .`でQ4_K_Mを取得し、`./build/bin/llama-server -m Hy-MT3-30B-A3B-Q4_K_M.gguf --jinja -ngl 99 -c 8192`で起動する。これは配布者が掲載した手順であり、この登録で実機動作を独立検証したものではない。

## 変更履歴

- 2026-12-16: 初回登録
