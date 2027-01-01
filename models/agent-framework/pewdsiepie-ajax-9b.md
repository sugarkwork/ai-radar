---
name: "Ajax-9B"
genre: "agent-framework"
url: "https://huggingface.co/pewdsiepie/Ajax-9B"
model: "pewdsiepie/Ajax-9B"
license: "apache-2.0"
downloads: 27
likes: 35
created: "2026-12-29"
updated: "2027-01-01"
flags: []
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/yupengfei990919/status/2138879548355666046"]
fetched_at: "2027-01-01T07:30:57Z"
---

# Ajax-9B

## 出来ること

- 配布者は、ウェブ検索やエージェントタスク向けに調整したモデルと説明しています。GAIA、BrowseComp、WideSearchの結果もモデルカードに掲載されていますが、いずれも配布者の報告値です。

## 目的・背景

- モデルカードによると、Qwen 3.5 9Bをベースに、拒否応答の除去、ツール選択ルーター、合成タスクによる学習、LoRA微調整、GRPOを用いて作成されています。拒否応答の除去についても配布者の説明です。

## 収録ファイル

- 配布者は本リポジトリをBF16の9Bモデルとして示し、フルサイズを19.3 GBと記載しています。GPTQ、GGUF、MLXの各版は別リポジトリとして案内されています。

## 実行条件

- モデルカードの起動例はvLLM 0.36.0、BF16、最大モデル長262144、GPUメモリ使用率0.80を指定しています。カードにはフルサイズ19.3 GB、48 GB GPU向けとの記載があります。実機で必要となる総メモリ量や、一般的な家庭用PC・Macでの動作範囲は、このモデルカードからは確定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では、配布フォルダー内でvLLMサーバーを起動し、LoRAアダプターとツール呼び出し設定を指定します。OdysseusのCookbookがルーターを含む設定を扱うとの説明もあります。

## 変更履歴

- 2027-01-01: 初回登録
