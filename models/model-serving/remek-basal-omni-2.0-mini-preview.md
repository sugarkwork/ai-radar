---
name: "basal-omni-2.0-mini-preview"
genre: "model-serving"
url: "https://huggingface.co/Remek/basal-omni-2.0-mini-preview"
model: "Remek/basal-omni-2.0-mini-preview"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "プレビュー版で、最終版は異なる可能性がある。実用上の有効性および手順の再現性は独立に確認していない。作者報告のベンチマークは指定された評価環境・テストに限られ、長文や正確な閾値・日付の処理などに制約がある。"
downloads: 324
likes: 3
created: "2026-11-14"
updated: "2026-11-23"
type: "model"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/ai_hakase_/status/2121742738320142819"]
fetched_at: "2026-12-17T00:00:00+09:00"
---

# basal-omni-2.0-mini-preview

## 出来ること

- テキストの状態（メッセージ、文書、検索結果など）について型付き質問に答え、指定された選択肢ごとの確率を返すモデル。作者の説明では、文章を生成せず選択肢の範囲内で判定する。作者報告のWerdykt v1成績はポーランド語・英語の5,000件で0.811。これは作者側の評価結果であり、独立検証ではない。

## 目的・背景

- basal-omni 2.0ファミリーの早期プレビューとして公開された小型モデル。Google Gemma 4 E4Bを基にポーランド語・英語の型付き判定で微調整したと作者が説明している。最終版はプレビューと異なる可能性がある。

## 収録ファイル

- モデルカード記載の構成物はmodel.safetensors、tokenizer、chat_template.jinja、processor_config.json、CALIBRATION.json、CALIBRATION.o2.json、basal.json、SHA256SUMS。重みのライセンスはApache-2.0と記載。画像・音声エンコーダーも含むが、このプレビューはテキストのみで学習・評価されており、メディア入力の回答は評価されていない。

## 実行条件

- モデルカードはbasalエンジン2.8.0を案内。NVIDIA GPUではモデル重み約16 GBが必要で、GPUに応じてfastまたはeagerモードを使用する。Apple Siliconでは`--mode eager --device mps`を指定し、32 GB以上のメモリを推奨。双方向読解はプロンプト4,096トークンまでで、それを超えると一方向読解になる。作者記載の環境要件・仕様であり、この環境での動作確認はしていない。

対応言語: テキストの型付き判定についてポーランド語と英語。作者はWerdyktを両言語で評価したと記載。その他の自然言語の対応は確認できない。（出典: https://huggingface.co/Remek/basal-omni-2.0-mini-preview）
日本語対応: 日本語対応の明示的な記載を確認できず、不明。モデルカードはポーランド語・英語での微調整と評価を説明しているが、それだけでは日本語の対応・非対応を確定できない。（出典: https://huggingface.co/Remek/basal-omni-2.0-mini-preview）

## 使い方

- 公式モデルカード記載の例：Python 3.12のuv仮想環境を作成し、CUDA 12.8向けPyTorchとbasal 2.8.0のmedia extraを導入する。次に`basal-serve --model Remek/basal-omni-2.0-mini-preview --name basal-omni-2.0-mini-preview --port 8000`でサーバーを起動し、`POST /v1/systemone`へstateと型付きquestionsを含むJSONを送る。モデルカードにはcurlによるリクエスト例も掲載されている。これはモデルカードに掲載された手順であり、実行・再現確認はしていない。

## 変更履歴

- 2026-12-16: 初回登録
