---
name: "Sage S2.1 Flash"
genre: "other"
url: "https://huggingface.co/internlm/Sage-S2.1-Flash"
license: "MIT"
flags: ["unverified"]
risk_notes: "公式配備ガイドによると、vLLMでは並列ツール呼び出し時の画像対応付けに修正パッチが必要。非ストリーミング応答にも推論区切りやツール呼び出しの既知の問題がある。科学入力には別途エンコーダー等の設定が必要。ベンチマークは作者側の報告で独立検証は未確認。"
model: "internlm/Sage-S2.1-Flash"
downloads: 3153
likes: 147
created: "2026-11-15"
updated: "2026-12-23"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Romka2x/status/2123561098360094781"]
fetched_at: "2026-12-25T07:27:11Z"
---

# Sage S2.1 Flash

## 出来ること

- 公式カードによると、科学データと自然言語指示を組み合わせ、分子グラフ、結晶構造、タンパク質配列・三次元構造などを扱う。予測、分類、部位の特定、定量分析、構造推論を想定。検索・プログラミング・外部ツールを組み合わせた研究作業も対象とする。

## 目的・背景

- 科学データを専用エンコーダーと学習済みプロジェクターで言語モデルの入力表現へ変換し、自然言語指示とともに処理する設計。公式カードは複数の研究・ツール利用ベンチマークの結果を掲載している。

## 収録ファイル

- 分割されたSafetensors重み、config.json、generation_config.json、chat_template.jinja、projectors/、vllm_patch/、deployment_guide.md、英語・中国語READMEを収録。科学入力用の共通ローダーは別のSage-SciPerceptionリポジトリから取得する。

## 実行条件

- 公式ガイドでは約645 GBのBF16重みを使用し、vLLMとSGLangの例はH200 GPU 8基。LMDeploy、vLLM、SGLangの構成例がある。各エンジンでリポジトリ独自のトークナイザーを使うためtrust-remote-codeを指定する。vLLM 0.33.0には付属パッチを適用し、SGLangは0.5.20以降と配布テンプレートを使用する。H100/H200ではBF16 KVキャッシュを維持する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配備ガイドに従って推論エンジンを準備し、必要なパッチと設定を適用してモデルを配備する。科学入力を使う場合は対象形式の特徴量を抽出し、対応プロジェクターを通す。出力をモデルのテキスト埋め込みと組み合わせ、vLLMでenable-prompt-embedsを有効にして/v1/completionsへ渡す。詳細はモデルカードのInference with Scientific Projectorsを参照。

## 変更履歴

- 2026-12-25: 初回登録
