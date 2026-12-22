---
name: "Muse Glimmer 1.5 30B Uncensored GGUF"
genre: "other"
url: "https://huggingface.co/aimlapi/Muse-Glimmer-1.5-30B-Uncensored-GGUF"
model: "aimlapi/Muse-Glimmer-1.5-30B-Uncensored-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "配布者は8 GB RAMでの動作や少ない拒否を投稿で主張しているが、このページには8 GB環境での実行条件は示されていない。モデルカードの拒否テストは少数プロンプトによる配布者の自己報告で、独立検証ではない。記載された速度・一致率もページ上で再測定していないと明記されている。"
downloads: 18583
likes: 92
created: "2026-12-19"
updated: "2026-12-21"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/NFT_Chen/status/2134972198368804922"]
fetched_at: "2026-12-21T22:18:22Z"
---

# Muse Glimmer 1.5 30B Uncensored GGUF

## 出来ること

- MetaのMuse Glimmer 1.5 30Bをベースに、拒否方向の編集を重みへ適用したGGUFモデル。モデルカードはテキスト・画像入力に対応するファイル構成と、llama.cppでの起動例を掲載している。拒否を減らす効果は配布者の説明および限定的な自己テスト結果であり、独立評価ではない。

## 目的・背景

- 配布者の説明では、拒否に関わる方向を重みから除去した実験的なビルド。標準GGUFへ適用するLoRAも掲載されている。

## 収録ファイル

- モデルカードにはQ8_0からIQ2_XXSまでの量子化モデル、編集済みモデル用LoRA、画像入力用BF16/F16 vision projectorが記載されている。モデルファイルは1つ選び、画像を使う場合はvision projectorを追加する案内。

## 実行条件

- モデルカードはllama.cppのcommit af0cdb0でテストしたと記載。掲載コマンドはQ4_K_Mファイルを指定し、--jinja、-ngl 99、-c 8192、-np 1、-fa onを使用する。画像入力時は--mmprojと--image-max-tokens 4096を追加する。必要メモリはファイル容量以外の実行条件を含めて明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載例: llama-server -m Muse-Glimmer-1.5-30B-Uncensored-Q4_K_M.gguf --jinja -ngl 99 -c 8192 -np 1 -fa on。画像入力では --mmproj mmproj-Muse-Glimmer-1.5-30B-Uncensored-BF16.gguf --image-max-tokens 4096 を追加する。ファイル名や実行環境に合わせて確認が必要。

## 変更履歴

- 2026-12-22: 初回登録
