---
name: "DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF"
genre: "model-serving"
url: "https://huggingface.co/AtomicChat/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF"
model: "AtomicChat/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF"
license: "mit"
flags: ["unverified"]
risk_notes: "Maya DS4 r7はQ3_K・Q2_KのEngram形式に非対応と配布者が記載。投稿にあるOptane向けブランチは別配布物であり、このモデルのOptane最適化効果は確認できない。画像入力はコンパクト版2種では未検証。"
downloads: 104701
likes: 54
created: "2026-12-14"
updated: "2026-12-21"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2133503995486392621"]
fetched_at: "2026-12-25T05:33:54Z"
---

# DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF

## 出来ること

- DeepSeek V4.1 Flash 1214のGGUF量子化版。llama.cppによるローカル文章生成向け。画像入力には別配布のBF16 vision projectorが必要。配布者は画像入力をAD-MXFP4で試験したと説明しており、コンパクト版での画像入力は未検証。

## 目的・背景

- AtomicChatは既存のRCOテンソル配分を1214構成に適用し、出力層にGSQ・GPTQの候補から校正誤差が小さいコードを選択したと説明している。RCO探索自体は再実行していない。評価のtop-1は参照モデルとの次トークン一致率で、タスク正答率を表さない。

## 収録ファイル

- 各構成はEngramを含む7シャード。配布表ではIQ2_XXS-Engram-Q3_Kが222.88 GB、IQ1_Mが231.47 GB、IQ2_XS-Engram-Q2_Kが246.09 GB、IQ2_XXSが248.99 GB、IQ2_XSが292.17 GB、Q2_K-Fastが303.70 GB。IQ4_NL版ではシャード3が110.60 GBのEngram。SHA256SUMS、テンソル配分表、測定結果、チャットテンプレートも掲載。任意のvision projectorは972 MB。

## 実行条件

- 配布者のテキスト生成試験は8×A100 80 GB、llama.cpp a1029209。必要なRAM・VRAMはコンテキスト長とオフロード設定に依存する。Maya DS4 r7向けにはIQ4_NL EngramのIQ1_M、IQ2_XXS、IQ2_XS、Q2_K-Fastを指定。配布者はGGUFヘッダーを確認したがMayaでの一貫した動作試験は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 同一構成の7シャードを同じフォルダーに置き、SHA256SUMSで照合して先頭シャードをllama-serverに指定する。モデルカードのコンパクト版例では -ngl 99 -fa on -c 8192 -np 1 --jinja --host 127.0.0.1 --port 8956 を使用。画像入力時は対応するBF16 projectorを --mmproj で指定する。

## 変更履歴

- 2026-12-25: 初回登録
