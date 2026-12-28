---
name: "Firworks Gemma 4 E2B Pro 40L"
genre: "other"
url: "https://huggingface.co/Firworks/gemma-4-E2B-pro-40L"
model: "Firworks/gemma-4-E2B-pro-40L"
license: "gemma"
flags: ["unverified"]
risk_notes: "ベンチマーク、学習条件、KVキャッシュ値は配布者の報告であり、独立に再現・検証されていない。モデルカードにはより新しい45層版への案内もある。"
downloads: 137
likes: 1
created: "2026-12-08"
updated: "2026-12-11"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/rS_alonewolf/status/2131055338061205506"]
fetched_at: "2026-12-28T02:37:28.115262+00:00"
---

# Firworks Gemma 4 E2B Pro 40L

## 出来ること

- Gemma 4 E2B-itを基にした40層の画像・テキスト対応モデル。モデルカードは推論・コーディング用途などを挙げ、Transformersでの読み込み例を掲載している。音声・画像タワーは保持したと配布者が説明している。

## 目的・背景

- 配布者は、E2BのKV共有領域に5層を追加し、KVキャッシュを増やさず推論能力を高める目的で構成したと説明している。学習では複数深度の損失を併用したと報告。これらの手法説明とベンチマーク結果は配布者の記述であり、独立検証ではない。

## 収録ファイル

- Hugging Face上のSafetensorsチェックポイント。ページ表示ではBF16、約6Bパラメータ。静的量子化版とimatrix量子化版は別の配布ページとして案内されている。

## 実行条件

- モデルカードの例はPython、PyTorch、Transformersを使い、`Gemma4ForConditionalGeneration`でBF16読み込み、`device_map="auto"`を指定する。掲載ベンチマークは配布者によるRTX 4090でのgreedy評価。必要なTransformers等のバージョンや最低GPUメモリは明記されていない。

対応言語: Gemma 4ファミリーについてGoogleの公式モデルカードは140超の言語をサポートすると記載。Firworks派生版個別の言語評価・保証は不明。（出典: https://huggingface.co/google/gemma-4-E2B）
日本語対応: Google公式のGemma 4ファミリー資料は140超の言語をサポートするとするが、掲載箇所では日本語を個別に列挙していない。Firworks派生版の日本語対応範囲はこの資料から確定できない。（出典: https://huggingface.co/google/gemma-4-E2B）

## 使い方

- モデルカードのQuick Startに従い、`AutoTokenizer.from_pretrained`でトークナイザーを読み込み、`Gemma4ForConditionalGeneration.from_pretrained`でモデルを読み込む。メッセージをチャットテンプレートに通してトークナイズし、`generate`で生成する例が掲載されている。

## 変更履歴

- 2026-12-28: 初回登録
