---
name: "NVIDIA Nemotron 3.5 Parse"
genre: "other"
url: "https://huggingface.co/nvidia/Nemotron-3.5-Parse"
model: "nvidia/Nemotron-3.5-Parse"
license: "openmdw-1.1"
downloads: 22854
likes: 289
created: "2026-09-03"
updated: "2026-12-31"
flags: []
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2126473650329243808"]
fetched_at: "2027-01-02T01:53:15Z"
---

# NVIDIA Nemotron 3.5 Parse

## 出来ること

- 文書ページ画像からテキスト、読み順、見出し・段落・表・チャートなどの意味クラス、バウンディングボックスを抽出する。表やチャートは構造化データにでき、Markdown、HTML、JSONなどへの出力を支援する。スキャン、レンダリング済みPDF、スライド、フォーム、レポートなどがモデルカード記載の用途。ParseBenchの75.20は2,078ページに対するトリプルパス評価で、パス数や領域統合、生成設定、採点手順に依存する。

## 目的・背景

- NVIDIA名義の記事は、文書を単語認識だけでなく読み順や表・チャートの関係を保った構造として扱う狙いを説明している。学習用データとしてSynthetic Charts V1（9.98M例）、Synthetic Tables V1（1M例）、OCR Synthetic Multilingual v2（7.9M例）を挙げ、SFT後にGRPOを使うRLVRを説明。SFTとGRPOの比較値は記事が報告する開発チェックポイントの比較であり、公開モデル同士の比較や独立実測ではない。

## 収録ファイル

- モデル重み、tokenizer関連ファイル、推論・後処理ヘルパー等がモデルリポジトリに掲載されている。ファイル一式の取得や個別ファイル構成の網羅確認はしていない。

## 実行条件

- モデルカードにTransformers利用例があり、`transformers`、`torchvision`、`timm`を導入して`AutoModel`と`AutoProcessor`からロードする手順が示されている。serving文書はvLLMと任意のDFlash2 speculative decodingの例を示す。記載されたベンチマーク条件はH200、BF16など個別条件に依存し、他環境での速度や必要メモリはここでは確定していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例に沿い、依存パッケージを導入して画像ページを読み込み、`AutoProcessor`で入力を作り`AutoModel`で生成する。文書解析用タスク文字列は `</s><s><predict_bbox><predict_classes><output_markdown><predict_text_in_pic>`。PDFはページ画像にレンダリングして入力する。vLLMサービングと後処理ヘルパーはモデルカード内の個別手順を参照する。

## 変更履歴

- 2027-01-02: 初回登録
