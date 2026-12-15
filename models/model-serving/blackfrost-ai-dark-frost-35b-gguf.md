---
name: "Dark-Frost-35B-GGUF (UD-IQ4_XS)"
genre: "model-serving"
url: "https://huggingface.co/Blackfrost-AI/Dark-Frost-35B-GGUF"
model: "Blackfrost-AI/Dark-Frost-35B-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "モデルカードは本リリースを実験的と明記しています。VRAM使用量などの動作・性能値は配布者による報告で、独立検証は未確認です。投稿者が述べるQwenの更新内容も、この対象リポジトリの記載だけではQwen側の一次資料と照合できていません。"
downloads: 3670
likes: 15
created: "2026-12-06"
updated: "2026-12-07"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/Blackfrost_AI/status/2129991675598831897"]
fetched_at: "2026-12-15T07:44:29Z"
---

# Dark-Frost-35B-GGUF (UD-IQ4_XS)

## 出来ること

- 配布者の説明では、Qwen4-35B-A3Bを基にした実験的なGGUF量子化モデルで、テキストと画像入力に対応します。llama.cppを使ったローカル推論の手順が掲載されています。

## 目的・背景

- 配布者は、Layer-1 PLEブリッジを調整した実験的リリースと説明しています。投稿者はQwenのMTPファイル更新に合わせてモデルを調整したと述べています。これは投稿者・配布者の説明であり、独立した評価結果ではありません。

## 収録ファイル

- モデルカード記載では、コアモデルとMTPを含む分割GGUF、PLE n-gramテーブルの第2シャード、BF16/F32の画像プロジェクター、SHA-256マニフェストを収録。任意の単体Q8_0 MTP draft headも案内されています。

## 実行条件

- モデルカードはqwen4expと外部PLEに対応する最近のllama.cppビルドを要件として挙げ、2つのGGUFシャードを同じフォルダーに置くよう説明しています。例として24GB VRAMまたは24–32GB Apple Siliconでの構成と、4–16GB GPUにシステムRAMを併用する構成が記載されています。これらの動作実績は配布者の報告です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載の例：llama.cppで `llama-server -m UD-IQ4_XS/Dark-Frost-35B-UD-IQ4_XS-00001-of-00002.gguf -ngl 99 -c 32768 --jinja --host 127.0.0.1 --port 8080` を実行します。画像入力を有効にする場合は `--mmproj mmproj-BF16.gguf` を追加する手順です。低VRAM向け設定、HF CLI経由の取得、任意のMTP draft head利用例もモデルカードにあります。

## 変更履歴

- 2026-12-15: 初回登録
