---
name: "Huihui-DeepSeek-V4.1-Flash-1214-GGUF"
genre: "model-serving"
url: "https://huggingface.co/huihui-ai/Huihui-DeepSeek-V4.1-Flash-1214-GGUF"
model: "huihui-ai/Huihui-DeepSeek-V4.1-Flash-1214-GGUF"
license: "mit"
downloads: 0
likes: 10
created: "2026-12-22"
updated: "2026-12-22"
flags: ["unverified"]
risk_notes: "配布ページはモデルサイズを748B parametersと記載し、UD-IQ1_Mを250 GB、UD-IQ1_Sを233 GBとしています。必要な実メモリ、各環境での実行可否、生成品質や拒否抑制の程度は確認できていません。作者は低い量子化ほど警告が増えると述べています。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/support_huihui/status/2135346831404224541"]
fetched_at: "2026-12-22T23:01:03+00:00"
---

# Huihui-DeepSeek-V4.1-Flash-1214-GGUF

## 出来ること

- 作者は、DeepSeek-V4.1-Flash-1214をベースにabliterationを適用したGGUFモデルとして掲載しています。作者の説明によると、変更対象は0始まりのレイヤー8〜28で、expert部分には適用していません。これは作者の説明であり、拒否抑制の効果や実用性を独立に検証したものではありません。

## 目的・背景

- 投稿者は、新しいGGUF量子化版として本モデルを紹介し、低い量子化版では警告が増えると述べています。

## 収録ファイル

- 配布ページにはUD-IQ1_S（233 GB）、UD-IQ1_M（250 GB）、UD-IQ2_XXS（300 GB）が掲載されています。量子化ファイルの容量としての記載で、実行時に必要なメモリ量を示すものではありません。

## 実行条件

- 配布ページはllama.cppの利用手順を記載し、WindowsではWinGet、macOS/Linuxではインストールスクリプト、またはソースビルドを案内しています。llama.cppの最新版を使う例もあります。必要なRAM/VRAMや、各OS・バックエンドでの実行可否はページ上で明確に確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページのllama.cpp例では、UD-IQ1_Mを指定して `llama serve -hf huihui-ai/Huihui-DeepSeek-V4.1-Flash-1214-GGUF:UD-IQ1_M` でサーバーを起動するか、`llama cli -hf huihui-ai/Huihui-DeepSeek-V4.1-Flash-1214-GGUF:UD-IQ1_M` で端末から推論します。Windowsの例では先に `winget install llama.cpp` を実行します。これらは掲載された手順であり、実機での動作確認はしていません。

## 変更履歴

- 2026-12-22: 初回登録
