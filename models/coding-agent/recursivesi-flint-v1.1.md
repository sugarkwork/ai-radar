---
name: "Flint 1.1"
genre: "coding-agent"
url: "https://huggingface.co/RecursiveSI/flint-v1.1"
model: "RecursiveSI/flint-v1.1"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "公式モデルカードのGetting startedでは、SGLangキットで1レプリカあたりB300またはH200 GPUが必要とされ、重みは約80 GBと記載。一方、カード上部の一般的なvLLM実行例もあり、両者の対応条件は記載だけでは確定できない。性能値は作者による評価報告で、独立実測ではない。"
downloads: 7096
likes: 447
created: "2026-12-02"
updated: "2026-12-02"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/jun1228909/status/2131039863537553760"]
fetched_at: "2026-12-15T07:25:10.211623+00:00"
---

# Flint 1.1

## 出来ること

- Recursiveの説明では、コードベースの調査、バグ修正、機能実装、テスト作成を想定したテキスト入出力モデル。複数ターンのツール利用に対応するとしている。

## 目的・背景

- Flint 1.1はFlintと同じ事前学習済みベースモデルを使った新しい事後学習版。Recursiveは、コーディングエージェントでのツール利用と複数ハーネス間の汎化を改善したと説明している。カードに掲載された評価値はRecursiveの報告値。

## 収録ファイル

- 公式カードによると、BF16チェックポイント、モデル設定、トークナイザー、チャットテンプレート、SGLangサービングキットを収録。量子化版はNVIDIAおよびApple Silicon向けに別途用意される。

## 実行条件

- 公式Getting startedでは、SGLangキットを使う場合、1レプリカにつきB300またはH200 GPUが必要で、チェックポイントのダウンロード量は約80 GB。カード上部にはvLLMの例もあるが、Getting startedはTransformersのモデリングコードが未収録とし、SGLangキットを案内している。利用するランタイムとハードウェアの組み合わせを確認すること。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのSGLang手順では、まず `pip install -U huggingface_hub openai` を実行し、`hf download RecursiveSI/flint-v1.1 --local-dir flint-v1.1` でモデルを取得する。取得先ディレクトリで `docker build -t flint-sglang sglang` を実行し、B300では `sglang/serve_b300.sh`、H200では `sglang/serve_h200.sh` を使ってサーバーを起動する。起動後は付属の `python3 sglang/example_client.py --base-url http://localhost:30000/v1` で例を実行できる。公式カードに掲載された手順であり、この登録では実行・再現確認していない。

## 変更履歴

- 2026-12-15: 初回登録
