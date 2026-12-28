---
name: "Gemma 4 E2B-it"
genre: "other"
url: "https://huggingface.co/google/gemma-4-E2B-it"
model: "google/gemma-4-E2B-it"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "モデルカードは多言語対応を35以上の言語と説明しているが、対応言語の完全な一覧や日本語の明示は確認できない。実行時の必要メモリや対応ハードウェアの具体的条件は記載を確認できず。"
downloads: 2211803
likes: 1250
created: "2026-03-02"
updated: "2026-11-03"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/rS_alonewolf/status/2131055338061205506"]
fetched_at: "2026-12-28T02:39:08Z"
---

# Gemma 4 E2B-it

## 出来ること

- Googleのモデルカードでは、テキスト・画像・音声の入力を扱い、テキストを生成するモデルと説明されている。文章生成、コード生成、推論、画像理解、音声認識、音声から別言語へのテキスト翻訳などの用途が挙げられている。これらはモデル提供者による説明であり、個別環境での性能を独立に確認したものではない。

## 目的・背景

- Gemma 4ファミリーの小型モデルで、E2Bはエッジ機器やローカル実行向けとして案内されている。対象はinstruction-tuned版。

## 収録ファイル

- Hugging Faceの公式モデルリポジトリにモデルカードとモデルファイルが公開されている。

## 実行条件

- 公式モデルカードのTransformers例は `transformers`、`torch`、`accelerate` を導入し、`AutoProcessor` と `AutoModelForMultimodalLM` でモデルを読み込む。実行に必要なメモリ量や具体的なGPU条件は確認できない。

対応言語: モデルカードは出力を含む多言語機能について「35以上の言語を標準でサポート」と説明。対応言語の完全な一覧は確認できない。音声入力・音声翻訳はE2Bを含む対応モデルで可能とされるが、言語ごとの条件は不明。（出典: https://huggingface.co/google/gemma-4-E2B-it）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では、`AutoProcessor.from_pretrained("google/gemma-4-E2B-it")` と `AutoModelForMultimodalLM.from_pretrained(..., device_map="auto")` で読み込む。会話メッセージを `processor.apply_chat_template` で処理し、`model.generate` で出力を生成する。音声入力例も掲載されている。

## 変更履歴

- 2026-12-28: 初回登録
