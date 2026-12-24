---
name: "GLM-5.4 Uncensored Abliterated GGUF"
genre: "model-serving"
url: "https://huggingface.co/aimlapi/GLM-5.4-Uncensored-Abliterated-GGUF"
model: "aimlapi/GLM-5.4-Uncensored-Abliterated-GGUF"
license: "other"
downloads: 543
likes: 28
created: "2026-12-23"
updated: "2026-12-23"
flags: ["unverified"]
risk_notes: "モデルカード記載の拒否率・MMLU値は配布者が提示した結果で、再実施していないと明記されている。長文脈とツール呼び出しは未テスト。8枚のA100での実行記載から、個人環境での実用速度は判断できない。"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2136097064945701240"]
fetched_at: "2026-12-24T16:01:59+00:00"
---

# GLM-5.4 Uncensored Abliterated GGUF

## 出来ること

- GLM-5.4をベースに、拒否応答を減らす編集を施したと配布者が説明するテキスト専用GGUFモデル。モデルカードにはIQ1_M量子化版をllama.cppで起動する手順がある。画像入力には対応しない。

## 目的・背景

- 大規模なGLM-5.4を量子化し、ローカル実行向けに配布するもの。配布者は拒否関連の重み編集を行い、約780 GBから185 GBにしたと説明している。

## 収録ファイル

- IQ1_MのGGUF 5分割で合計185.00 GB。各ファイルは約26.20〜39.98 GBで、5ファイルすべてを同じフォルダーに置くよう案内されている。モデルカードにはSHA256SUMSで照合する手順もある。

## 実行条件

- モデルカードにはllama.cppのGLM-5.4対応ブランチをビルドし、分割ファイルの先頭を指定して起動する手順がある。配布者が記載する実行確認環境はA100 40 GBを8枚。長文脈とツール呼び出しは未テストとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの案内に従い、GGUF 5ファイルをダウンロードして同じフォルダーに置き、SHA256SUMSを確認する。次にllama.cppのPR #35707ブランチを取得してCUDA有効でビルドし、llama-serverの-mに先頭のGGUFファイルを指定する。配布者によると、同じフォルダーにある残りの分割ファイルは自動検出される。

## 変更履歴

- 2026-12-24: 初回登録
