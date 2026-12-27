---
name: "CCORE Web Coder 4B"
genre: "coding-agent"
url: "https://huggingface.co/ccore/CCORE-Web-Coder-4B"
model: "ccore/CCORE-Web-Coder-4B"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "モデルカードのシステムプロンプトは画面に表示する文章を英語にするよう指定している。日本語入力への対応や日本語出力の品質は一次資料で確認できない。生成物の品質・実用性は独立検証していない。"
downloads: 25730
likes: 97
created: "2026-11-20"
updated: "2026-11-24"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2124641835213537648"]
fetched_at: "2026-12-27T06:50:01Z"
---

# CCORE Web Coder 4B

## 出来ること

- 作者の説明では、単一の brief からWebサイト、スライドデッキ、Webインフォグラフィックを生成し、Reactコンポーネント・スタイル・インタラクションを含む単一のHTMLファイルを返す。モデルカード掲載のシステムプロンプト例は、ブラウザで直接開けるHTMLを返し、React・ReactDOM・BabelをCDNから読み込むよう指示している。生成品質や各用途での実用性は独立検証していない。

## 目的・背景

- 作者は、4B規模のモデルが一度の生成でデザインと実装をどこまで扱えるか試す目的で作成したと説明している。訓練では brief と完成したReact文書を組み合わせ、ブラウザ上でレビューしたと述べている。

## 収録ファイル

- Safetensors形式の重み、GGUF量子化版（F16、Q4_K_M、Q8_0）、チャットテンプレート、設定・トークナイザー関連ファイルが掲載されている。

## 実行条件

- モデルカードはローカル実行にllama.cpp、Ollama、vLLMなどの手順を掲載し、macOS・Linux・Windows向けのllama.cpp起動例も示す。GGUF版はQ4_K_Mを例示。生成HTMLはReact、ReactDOM、BabelをCDNから読み込むため、モデルのローカル実行とは別にブラウザからCDNへのアクセスが必要となる。

対応言語: モデルカードのタグと掲載されたシステムプロンプトの可視テキスト指定は英語。入力言語の対応範囲は明記されていない。（出典: https://huggingface.co/ccore/CCORE-Web-Coder-4B）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- GGUFを対応ランナーで読み込み、モデルカード掲載のシステムプロンプトを設定して、対象読者・含める情報・ページの目的をbriefに記述する。例としてllama.cppでは `llama serve -hf ccore/CCORE-Web-Coder-4B:Q4_K_M` または `llama cli -hf ccore/CCORE-Web-Coder-4B:Q4_K_M` を実行する。生成HTMLを `index.html` として保存し、ブラウザで開く。

## 変更履歴

- 2026-12-27: 初回登録
