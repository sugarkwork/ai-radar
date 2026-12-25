---
name: "RadixArk_DaisyRose-27B-GGUF"
genre: "coding-agent"
url: "https://huggingface.co/bartowski/RadixArk_DaisyRose-27B-GGUF"
model: "bartowski/RadixArk_DaisyRose-27B-GGUF"
license: "apache-2.0"
downloads: 16710
likes: 32
created: "2026-11-18"
updated: "2026-11-18"
flags: []
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/aiaicreate/status/2123561641853981048"]
fetched_at: "2026-12-25T06:52:17Z"
---

# RadixArk_DaisyRose-27B-GGUF

## 出来ること

- RadixArkのDaisyRose-27Bをローカル推論向けにGGUF量子化した配布物。テキスト生成、ツール呼び出し形式の出力、対応する画像プロジェクターを使用した画像入力を扱えると配布者は説明している。MTP層も収録されている。

## 目的・背景

- 元モデルはRadixArkがQwen3.8-27Bを強化学習したマルチモーダル推論モデル。bartowski版はメモリ容量に応じて量子化精度を選べる。配布者は重要度行列を用いた量子化と、モデルに合わせたテンソル精度配分を説明している。元モデルの評価値はこの量子化版の独立評価を意味しない。

## 収録ファイル

- モデルカードにはIQ2_XXS（8.76 GB）、Q4_K_M（17.33 GB）、Q5_K_M（20.79 GB）、Q8_0（29.05 GB）、BF16（54.66 GB、分割）などを掲載。画像入力用のbf16/f16 mmproj、imatrix、校正用テキスト、テンソル配置情報も案内されている。

## 実行条件

- 配布者はllama.cpp b12412で量子化したと記載。新規対応アーキテクチャの場合は同版以降が必要。LM Studio、koboldcpp、Jan AI等との互換性も配布者が案内している。モデルファイルの容量に加え、コンテキストや実行時バッファ用のメモリが必要。画像入力には対応mmprojを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 対応版のllama.cppを用意し、`llama-server -hf bartowski/RadixArk_DaisyRose-27B-GGUF:Q4_K_M` で起動する。既定のチャットUIは http://localhost:8080 。手動配置で画像入力を使う場合は `--mmproj` を指定する。MTPを使う場合は `--spec-type draft-mtp` を追加する。

## 変更履歴

- 2026-12-25: 初回登録
