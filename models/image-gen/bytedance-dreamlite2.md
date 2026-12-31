---
name: "DreamLite2"
genre: "image-gen"
url: "https://huggingface.co/ByteDance/DreamLite2"
model: "ByteDance/DreamLite2"
license: "cc-by-nc-4.0"
downloads: 0
likes: 43
created: "2026-12-30"
updated: "2026-12-31"
flags: ["unverified"]
risk_notes: "モデルカードはBaseとMobileのバリアントを案内する一方、利用例では別の配布先ID（echrao/DreamLite2-base、echrao/DreamLite2-mobile）も示されている。対象リポジトリ内で実際に利用可能な重みの状態と、記載された利用例がそのまま動作するかは未確認。作者の論文にある速度・品質の評価は作者らの報告であり、独立実測ではない。"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/ren_ai_coach/status/2138526923646980455"]
fetched_at: "2026-12-31T10:01:26.721730+00:00"
---

# DreamLite2

## 出来ること

- テキストからの画像生成と、指示文による単一画像編集・複数画像を使った編集／構成を行う画像モデル。モデルカードにはDreamLite2 BaseとDreamLite2 Mobileの2種類が記載され、Mobileは4ステップ推論と説明されている。

## 目的・背景

- 作者らの説明では、画像生成と編集をモバイル端末上で扱うためのコンパクトなDiffusion Transformer。0.39BパラメータのハイブリッドDiTを用い、論文では1024×1024の生成・編集を4ステップで行う設計と評価を報告している。

## 収録ファイル

- モデルカードはBaseとMobileのバリアントを案内している。カードの推論例はBaseを`ByteDance/DreamLite2/DreamLite2-base`、Mobileを`ByteDance/DreamLite2/DreamLite2-mobile`から読み込む形式。一方、モデルカード冒頭の利用例は`ByteDance/DreamLite2`を指定しているため、各重みの配置と利用例との対応は確認が必要。

## 実行条件

- モデルカード記載のDiffusers利用例はPyTorchとCUDAを使い、`torch_dtype=torch.bfloat16`で読み込む。Requirementsには`Qwen3_5ForConditionalGeneration`依存と`transformers>=5.16.1`が記載されている。READMEはApple端末向けに`mps`へ切り替える案内も含むが、端末別の実行可否・必要メモリは未確認。重みのライセンスはCC BY-NC 4.0で、商用利用不可とカードに明記されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では、DiffusersからBaseまたはMobileのパイプラインを読み込み、プロンプトを渡して画像を生成する。Mobileの例は`DreamLite2MobilePipeline`と`num_inference_steps=4`を使う。画像編集の具体的な入力形式はモデルカード上の該当例を確認して利用する。

## 変更履歴

- 2026-12-31: 初回登録
