---
name: "Inkling 2 Small Lean (GGUF) v2 / Inkwell"
genre: "other"
url: "https://huggingface.co/nbKPS/Inkling-2-Small-Lean-GGUF"
model: "nbKPS/Inkling-2-Small-Lean-GGUF"
license: "apache-2.0"
downloads: 3693
likes: 1
created: "2026-12-09"
updated: "2026-12-27"
flags: ["unverified"]
risk_notes: "性能値と内部評価は配布者の測定・評価であり、独立検証ではない。配布者は主な用途を英語のコーディング等と説明しているが、他言語の対応範囲は確認できない。Annulの旧ビルドには、保持されたプロンプトを誤読する問題があり得るとモデルカードが注意している。"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/ren_ai_coach/status/2138060204101042642"]
fetched_at: "2026-12-31T21:42:04+00:00"
---

# Inkling 2 Small Lean (GGUF) v2 / Inkwell

## 出来ること

- 配布者は、ローカルでの英語のコーディング、ソフトウェアエンジニアリング、エージェント型ツール呼び出し、数学、科学、推論向けと説明している。テキスト専用で、元モデルのビジョンタワーは含まれない。

## 目的・背景

- thinkingmachines/Inkling-2-Smallを元に、使用頻度の低いエキスパートを層ごとに削減し、残したエキスパートを混合2-bit級に量子化した派生モデル。配布者は594Bから326.81B total / 18.85B active parametersへ削減したと記載している。

## 収録ファイル

- モデルカード記載の主な配布物は `Inkling-2-Small-Lean-v2-IQ2_XXS-IQ2_S.gguf`（96.74 GB / 90.10 GiB）。任意のDSparkドラフター、chat template、expert keep mask、SHA256SUMS、LICENSE等も掲載されている。

## 実行条件

- 配布者は128 GB級以上のユニファイドメモリ環境を想定し、AMD Strix HaloおよびApple Silicon向けAnnul手順を掲載している。Annul利用では対象ハードウェア向けにソースビルドが必要。Strix Haloの例はgfx1151用HSACOカーネルをhipccでビルドし、CMakeでサーバーをビルドする手順で、PCRE2 headersが必要とされる。カードにはllama.cpp等の利用例もある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードには、AnnulをビルドしてGGUF、chat template、バックエンド設定を指定し `annul_vellum_serve` を起動する例がある。また、llama.cppでは `llama serve -hf nbKPS/Inkling-2-Small-Lean-GGUF:IQ2_S` の例を掲載している。モデルカードはAnnulを `692ca88`（2026-12-27）以降にするよう記載し、それ以前の一部サーバー経路にプロンプト誤読の可能性があると注意している。

## 変更履歴

- 2026-12-31: 初回登録
