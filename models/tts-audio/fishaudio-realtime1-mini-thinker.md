---
name: "Fish Audio Realtime1-Mini-Thinker"
genre: "tts-audio"
url: "https://huggingface.co/fishaudio/realtime1-mini-thinker"
model: "fishaudio/realtime1-mini-thinker"
license: "other"
downloads: 2939
likes: 612
created: "2026-12-11"
updated: "2026-12-25"
flags: ["unverified"]
risk_notes: "公式モデルカードに記載された機能・性能は提供者の説明であり、独立した動作検証ではありません。標準 transformers.AutoModel ではそのまま読み込めず、FishOmniModelのカスタム実装またはサービングコードが必要です。モデル単体には音声合成・ターン検出がなく、エンドツーエンドの音声対話には別モデルが必要です。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Israfilv2/status/2133033194689544412"]
fetched_at: "2026-12-26T05:44:53.358084+00:00"
---

# Fish Audio Realtime1-Mini-Thinker

## 出来ること

- Fish Audioの説明では、因果的なストリーミング音声エンコーダーで音声を直接受け取り、中間のASR文字起こしを挟まずに推論し、発話用テキストまたは構造化ツール呼び出しを出力するモデルです。重みは35B総パラメータ／トークン当たり3B有効のMoE構成とされています。モデル単体は音声入力・テキスト／ツール出力で、音声合成やターン検出は含まれません。

## 目的・背景

- Realtime1-Mini音声エージェントを構成する推論モデルとして公開されています。提供者は、ターン検出モデルRealtime1-Mini-ATDとストリーミングTTSを組み合わせることで、全二重の音声エージェントを構成すると説明しています。投稿にある「感情を聞く」という主張は、確認した公式モデルカードの記載からは裏付けられません。

## 収録ファイル

- Hugging Faceの公式モデルページにSafetensors形式の重みとモデルカード、設定・トークナイザー関連ファイルが掲載されています。モデルカード上の重み型はBF16、モデルサイズは36B paramsです。

## 実行条件

- 公式モデルカードによると、独自アーキテクチャ `fish_omni` / `FishOmniModel` を使い、標準の `transformers.AutoModel` ではそのまま読み込めません。入力音声は16 kHzで処理する設計です。全二重の音声入出力には別のターン検出モデルとストリーミングTTSが必要です。

対応言語: Hugging Faceモデルページの表示タグにEnglishとChineseがあるが、モデルカード本文で利用者向けの対応自然言語一覧は確認できないため、対応言語は確定できない。（出典: https://huggingface.co/fishaudio/realtime1-mini-thinker）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードには音声・会話フォーマットと推論設定の説明があります。ChatML形式を使い、音声入力は `<|audio_start|>`、`<|audio_pad|>`、`<|audio_end|>` で表します。オフライン音声理解の既定例は `temperature=1.0, top_p=0.9, top_k=30`、ライブ音声エージェント呼び出しのtemperature例は0.6です。実行にはカスタムFishOmniModel実装またはサービングコードが必要です。

## 変更履歴

- 2026-12-26: 初回登録
