---
name: "Contour C2 Regular 95B-A7B DMix MTP"
genre: "model-serving"
url: "https://huggingface.co/nivhypyr/Contour-C2-NemoChonk-Nano-95B-A7B-GGUF"
license: "other"
flags: ["unverified"]
risk_notes: "投稿冒頭の29.40 GBはLite版で、指定URLは38.80 GBのRegular版。作者の性能測定は64 GB M5 Max環境に限られる。RegularのSnapdragon Xでの結果は第三者の自己申告。ビルドコードと校正用テキスト全文は非公開で、量子化をビット単位で再構築できない。作者は安全性評価を実施しておらず、生成コードの確認を推奨している。"
model: "nivhypyr/Contour-C2-NemoChonk-Nano-95B-A7B-GGUF"
downloads: 4406
likes: 1
created: "2026-12-21"
updated: "2026-12-24"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/crazyMLguy/status/2136253249737154731"]
fetched_at: "2026-12-25T05:40:59+00:00"
---

# Contour C2 Regular 95B-A7B DMix MTP

## 出来ること

- NemoChonk Nano 95B-A7B Previewの混合精度GGUF。テキスト・コード生成やllama.cppによるローカルサーバー運用に利用できる。MTPヘッドを内蔵し、画像入力には別配布のBF16 vision projectorが必要。作者はOpenCodeで作成した表計算ソフトの隠しテスト9/9、小規模なプログラミング言語Ternの16/16、HumanEval+の153/164を報告している。Ternの結果はRegular版のカードにも明記されている。これらは作者の評価結果であり、一般的な成功率を保証しない。

## 目的・背景

- 大規模MoEモデルをローカルで扱いやすくするため、元のMXFP4重みを量子化した非公式派生版。作者Nived RajendranはMe-DanielのDMixを参考に精度配分を設計したと説明している。主ネットワーク約95.19B、MTP約3.30B、トークン当たり約6.76Bがアクティブ。作者の比較ではRegularはLiteより元モデルとのKL divergenceが小さい。KLの低さだけではタスク精度の向上を確定できない。

## 収録ファイル

- 主要ファイルはContour-C2-95B-A7B-DMix-MTP.gguf（38.80 GB）。作者の仕様書にSHA-256、テンソル構成、パラメータ数が記載されている。SHA256SUMS、モデルカード、SPECS.md、LICENSE.md、評価結果、デモ関連資料も配布される。画像入力用projectorは別配布。

## 実行条件

- 作者の測定環境は64 GB統合メモリのApple M5 Max、Metal、llama.cpp b13448（3ea58b1）。カードはb13448以降を指定。4Kコンテキスト・MTP無効のプロセスピークは作者報告で38.706 GB。作者はWindows、Linux、CPU専用、NVIDIA・AMD GPU、32/48 GB Macを検証していない。カードには第三者によるRegularのSnapdragon X報告もあるが、作者は再現していない。画像入力には約3.38 GBの指定BF16 projectorと対応ランタイムが必要。ライセンス第2条はModel as a Service事業、または利用者と関連会社の連続12か月の合計売上が10億米ドルを超える場合に別途商用契約を要求する。第3条には一時的な社内評価などの例外がある。

対応言語: 作者の短文理解テストではスペイン語、日本語、タミル語、アラビア語が各1件合格。回答は英語。流暢さや文章生成品質は測定していない。（出典: https://huggingface.co/nivhypyr/Contour-C2-NemoChonk-Nano-95B-A7B-GGUF/blob/main/demos/everyday/README.md）
日本語対応: Regular版の作者テストで、日本語の短文から曜日と価格を抽出し、曜日を英語で回答する1件が合格。日本語生成品質や広範な対応は未確認。（出典: https://huggingface.co/nivhypyr/Contour-C2-NemoChonk-Nano-95B-A7B-GGUF/blob/main/demos/everyday/results.json）

## 使い方

- Hugging Face CLIで対象GGUFとSHA256SUMSを取得し、チェックサムを照合する。作者のクイックスタートでは対応するllama.cppで次のようにサーバーを起動する。

hf download nivhypyr/Contour-C2-NemoChonk-Nano-95B-A7B-GGUF Contour-C2-95B-A7B-DMix-MTP.gguf SHA256SUMS --local-dir .

llama-server -m Contour-C2-95B-A7B-DMix-MTP.gguf -c 32768 -ngl 999 -np 1 -fa on -ctk f16 -ctv f16 --no-context-shift --cache-ram 0 --host 127.0.0.1 --port 8080

ブラウザーでlocalhost:8080を開く。MTPを試す場合は --spec-type draft-mtp --spec-draft-n-max 1 を追加する。画像入力にはカード指定のrevisionのprojectorを取得し、--mmprojで指定する。OpenCode向けの設定例も配布されている。

## 変更履歴

- 2026-12-25: 初回登録
