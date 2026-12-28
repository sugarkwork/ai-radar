---
name: "Raon-1 mini"
genre: "coding-agent"
url: "https://huggingface.co/KRAFTON/Raon-1-mini"
model: "KRAFTON/Raon-1-mini"
license: "apache-2.0"
downloads: 6088
likes: 218
created: "2026-11-24"
updated: "2026-12-08"
flags: []
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/Krafton_AI/status/2125292128884654433"]
fetched_at: "2026-12-28T05:30:23Z"
---

# Raon-1 mini

## 出来ること

- KRAFTONのモデルカードによると、Raon-1 miniは会話・推論・エージェント用途向けの30B-A4B MoE言語モデル。ツール呼び出しに対応し、推論レベルをnone、low、medium、high、xhigh、maxから指定できる。DFlash2 draft modelを使ったspeculative decodingにも対応すると説明されている。評価値や性能上の説明はKRAFTONが提示した結果であり、独立した性能検証を示すものではない。

## 目的・背景

- KRAFTON AIが設計・学習したRaonモデルファミリーのオープンウェイトモデル。モデルカードは韓国語・英語・日本語・中国語・スペイン語・フランス語・タイ語で学習したと記載している。

## 収録ファイル

- Hugging Faceの公式リポジトリでモデルウェイト、設定ファイルなどを配布。公式カードはMXFP8およびNVFP4形式にも言及し、別リポジトリのDFlash2 draft modelをspeculative decoding向けに案内している。対象モデル本体の配布物はApache 2.0。学習データ、未配布ソフトウェア、ホストAPIおよびプレイグラウンドには同ライセンスが適用されない。

## 実行条件

- 公式カードにはTransformers、vLLM、SGLang、llama.cpp、MLXでの手順がある。Transformers例ではtransformersとaccelerateを導入し、trust_remote_code=Trueで読み込む。ハードウェア要件は形式・バックエンド・設定に依存する。公式カードはNVFP4で24GB VRAM上の256Kコンテキスト例を説明し、RTX 5090向けvLLM手順ではCUDA Toolkit 13とnvccを要求している。

対応言語: 公式カード記載の学習言語は韓国語、英語、日本語、中国語、スペイン語、フランス語、タイ語。これは学習言語の記載であり、個々のタスク・モデル出力品質の保証ではない。（出典: https://huggingface.co/KRAFTON/Raon-1-mini）
日本語対応: 日本語は公式カードが列挙する学習言語に含まれる。日本語の個別タスク別性能や品質保証はこの記載だけでは確認できない。（出典: https://huggingface.co/KRAFTON/Raon-1-mini）

## 使い方

- Transformersではpipeline("text-generation", model="KRAFTON/Raon-1-mini", trust_remote_code=True)で読み込み、チャット形式のmessagesを渡す。推論レベルは同梱コードでmodel.set_reasoning_effort("low")などと指定できる。noneを使う場合はチャットテンプレートにもenable_thinking=Falseを渡す。vLLMなどのOpenAI互換サーバーではリクエストにreasoning_effortを設定する手順が掲載されている。詳細なコマンドと設定は公式モデルカードを参照。

## 変更履歴

- 2026-12-28: 初回登録
