---
name: "LLM-jp-4.2-8B Thinking GGUF"
genre: "other"
url: "https://huggingface.co/llm-jp/llm-jp-4.2-8b-thinking-GGUF"
model: "llm-jp/llm-jp-4.2-8b-thinking-GGUF"
license: "apache-2.0"
downloads: 518
likes: 11
created: "2026-12-22"
updated: "2026-12-25"
flags: ["unverified"]
risk_notes: "配布者は研究開発用モデルであり本番サービスへの直接利用を想定していないと説明している。回答の正確性・安全性は用途に応じた評価が必要。必要な実行資源は選ぶ量子化形式や実行環境によって異なり、特定環境での動作は未確認。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mei_dai7158/status/2136371072442437673"]
fetched_at: "2026-12-26T04:54:11+00:00"
---

# LLM-jp-4.2-8B Thinking GGUF

## 出来ること

- LLM-jp-4.2-8b-thinkingのGGUF形式モデルを取得し、llama.cppなどを使ってローカルでテキスト生成を実行できる。モデルカードにはBF16およびQ4_K_Mのファイルが掲載されている。

## 目的・背景

- 国立情報学研究所 大規模言語モデル研究開発センターが開発したLLM-jp-4.2シリーズの8Bモデル。配布者は、知識・推論・コーディング・指示追従・エージェントの評価結果をモデルカードに掲載している。これは配布者による評価報告であり、独立した性能検証ではない。

## 収録ファイル

- リポジトリのファイル一覧で、BF16 GGUF（約17.2 GB）、Q4_K_M GGUF（約5.5 GB）、imatrix.gguf、paramsを確認。

## 実行条件

- モデルカードはllama.cppを使ったmacOS/Linux向けインストール例とWindows向けWinGet例を掲載。必要なメモリや各環境での実行可否は、実機の構成・選択するファイル・実行ソフトに依存する。

対応言語: モデルカードは英語と日本語を対象言語として表示し、評価にも日本語・英語のベンチマークを含める。利用可能な言語の完全な一覧や各言語での品質保証は確認できない。（出典: https://huggingface.co/llm-jp/llm-jp-4.2-8b-thinking-GGUF）
日本語対応: 日本語対応あり。モデルカードは日本語を対象言語として表示し、日本語ベンチマークを評価に含む。（出典: https://huggingface.co/llm-jp/llm-jp-4.2-8b-thinking-GGUF）

## 使い方

- モデルカード掲載のllama.cpp例：llama serve -hf llm-jp/llm-jp-4.2-8b-thinking-GGUF:BF16 でローカルのOpenAI互換サーバーを起動し、llama cli -hf llm-jp/llm-jp-4.2-8b-thinking-GGUF:BF16 でターミナルから推論する。Q4_K_Mなど別ファイルを使う場合はモデルカードと実行ツールの指定方法を確認する。

## 変更履歴

- 2026-12-26: 初回登録
