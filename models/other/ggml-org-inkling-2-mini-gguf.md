---
name: "Inkling 2 Mini GGUF"
genre: "other"
url: "https://huggingface.co/ggml-org/Inkling-2-Mini-GGUF"
model: "ggml-org/Inkling-2-Mini-GGUF"
license: "Apache-2.0（元モデルの公式カードに記載。GGUF配布ページに個別ライセンス表記は確認できず）"
downloads: 636803
likes: 105
created: "2026-11-20"
updated: "2026-11-25"
flags: ["unverified"]
risk_notes: "必要メモリはファイルサイズだけでは確定できず、実行環境や設定に依存します。日本語を含む個別言語の対応範囲は公式モデルカードで特定されていません。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2124355954854551821"]
fetched_at: "2026-12-26T20:48:51Z"
---

# Inkling 2 Mini GGUF

## 出来ること

- Inkling 2 MiniのGGUF量子化版をローカル推論環境で利用できます。元モデルはテキストと画像を入力し、テキストを生成するマルチモーダルモデルです。GGUF配布ページにはBF16、Q8_0、NVFP4、IQ4_NLのファイルとビジョンエンコーダーが掲載されています。

## 目的・背景

- 元モデルの公式カードでは、会話、指示追従、視覚タスク、コーディング支援、エージェント等に利用する開発者向けのオープンウェイトモデルと説明されています。これは提供者の用途説明であり、独立した評価結果ではありません。

## 収録ファイル

- 配布ページ記載の量子化ファイルはBF16（52.2 GB）、Q8_0（27.8 GB）、NVFP4（17.6 GB）、IQ4_NL（17.6 GB）。ビジョンエンコーダーはBF16版とQ8_0版があり、ページ上のサイズ表記は642 MB / 346 MBです。

## 実行条件

- 配布ページにはllama.cppのmacOS/Linux向けインストール例、WindowsのWinGet例、ソースビルド例があり、vLLM、Docker、Ollamaなどの起動例も掲載されています。ファイルのサイズは必要メモリの目安にはなりますが、実際の要件は実行環境や設定に依存します。

対応言語: 元モデル公式カードは英語および一般的な多言語サポートと記載。対応言語の完全な一覧や各言語の性能条件は提示されていない。（出典: https://huggingface.co/thinkingmachines/Inkling-2-Mini）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppでは、たとえば `llama serve -hf ggml-org/Inkling-2-Mini-GGUF:BF16` でサーバーを起動し、`llama cli -hf ggml-org/Inkling-2-Mini-GGUF:BF16` でCLI推論を行う手順が配布ページに記載されています。別の量子化を使う場合はタグ部分を対象の量子化名に置き換えます。

## 変更履歴

- 2026-12-26: 初回登録
