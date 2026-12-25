---
name: "AngelSlim Hy4-GGUF"
genre: "model-serving"
url: "https://huggingface.co/AngelSlim/Hy4-GGUF"
model: "AngelSlim/Hy4-GGUF"
license: "Tencent Hy License（元モデルの公式README記載。量子化配布物への適用条件は要確認）"
downloads: 14968
likes: 21
created: "2026-11-16"
updated: "2026-11-20"
flags: ["unverified"]
risk_notes: "Tencent公式READMEはHy4をTencent Hy Licenseで公開するとしていますが、この量子化配布物への適用条件は配布ページから確認できません。元モデルのライセンスと配布物に適用される条件を確認してください。ファイル容量とVRAM目安は配布者の記載です。"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/TencentAI_News/status/2123639913174417711"]
fetched_at: "2026-12-25T11:01:38Z"
---

# AngelSlim Hy4-GGUF

## 出来ること

- Hy4 VLをGGUF形式で利用できる量子化モデル群です。配布ページにはテキスト実行例と、別ファイルのmmprojを組み合わせた画像入力例が掲載されています。llama.cppでの利用方法が案内されています。

## 目的・背景

- 配布者はHy4 VLのGGUF版と独立したvision encoderファイルを提供すると説明しています。Q4_K_M、IQ2、STQ1_0等の量子化版を掲載しています。Tencent公式READMEはHy4をテキスト・画像理解に対応するMoEモデルと説明し、GGUF圧縮版をエンドツーエンドテスト用として案内しています。

## 収録ファイル

- 配布ページのモデルカードにはHy4-Q4_K_M.gguf（437.93 GiB）、Hy4-IQ2.gguf（309.58 GiB）、Hy4-STQ1_0.gguf（214.65 GiB）、mmproj-HY4-VL-BF16.gguf（2.49 GiB）の説明があります。Hugging Faceの表示ではTQ1_0 variantは230 GBです。STQ1_0には配布者指定のパッチが必要とされています。

## 実行条件

- 配布者の手順はllama.cppを利用します。画像入力には対応するVLテキストGGUFとmmprojファイルを組み合わせます。配布者は全重みをVRAMに載せる目安をQ4_K_M約438 GiB、IQ2約310 GiB、STQ1_0約215 GiBとし、KV cacheとmmproj分が別途必要としています。STQ1_0では配布ページ指定のllama.cppツリーとパッチが関係します。実際の必要量は環境により異なります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの例では `llama serve -hf AngelSlim/Hy4-GGUF:TQ1_0` でサーバーを起動し、`llama cli -hf AngelSlim/Hy4-GGUF:TQ1_0` でCLI実行します。画像入力の詳細例では `llama-mtmd-cli` に `-m` でテキストGGUF、`--mmproj` でvision encoderを指定し、`--image` とプロンプトを渡します。いずれも配布者掲載の手順です。

## 変更履歴

- 2026-12-25: 初回登録
