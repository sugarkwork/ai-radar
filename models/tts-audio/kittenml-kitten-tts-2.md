---
name: "KittenTTS 2"
genre: "tts-audio"
url: "https://huggingface.co/KittenML/kitten-tts-2"
model: "KittenML/kitten-tts-2"
license: "other"
flags: ["unverified"]
risk_notes: "unverified。公式モデルカードの説明とコード例を確認したが、実機での動作、音質、速度、必要GPU性能は独立に検証していない。「大きなGPUなしで実行可能」という投稿の表現は性能条件が明示されていないため、実用性は環境ごとに未確認。"
downloads: 163664
likes: 235
created: "2026-09-30"
updated: "2026-10-23"
type: "model"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/cutetoxicguy/status/2120637694594453645"]
fetched_at: "2026-12-20T19:34:29Z"
---

# KittenTTS 2

## 出来ること

- 公式モデルカードは、テキストから24 kHz音声を生成する1.7Bパラメータの音声言語モデルと説明している。内蔵音声または5〜30秒の単一話者音声を参照して生成できる。感情タグ、発声イベントタグ、三重括弧による強調にも対応すると説明されている。表現制御はベータで、効果は音声と文によって異なり、保証されない。

## 目的・背景

- モデルカードによると、モデルはS3 codec tokensを生成し、vocoderが24 kHz音声へ変換する。三値重みを含む配布形式によりモデル本体の保存量を抑える構成と説明されている。

## 収録ファイル

- 公式リポジトリには言語モデル、話者埋め込みモデル、音声参照データ、デコーダ、llama.cpp fork向けGGUFなどが含まれるとモデルカードに記載。モデル重みのライセンスには利用条件と帰属表示要件があるため、利用・再配布前にライセンス本文を確認すること。

## 実行条件

- Python版はPython 3.10以降とPyTorchが必要と公式モデルカードに記載されている。CPUではdeviceが自動検出され、そのまま実行可能との説明がある。投稿にあるApple silicon向けMLXおよびvLLMバックエンドは、この対象リポジトリの確認したモデルカードREADMEでは裏付けを確認できなかった。

対応言語: モデルカードは言語別の音声を含む16言語を列挙: Arabic, Chinese, Dutch, French, German, Hindi, Indonesian, Italian, Japanese, Korean, Polish, Portuguese, Russian, Spanish, Turkish, English。（出典: https://huggingface.co/KittenML/kitten-tts-2）
日本語対応: 日本語は言語別音声の対象として記載されている（JapaneseTrainConductor）。非英語テキストでは`normalize=False`を指定するよう案内されている。（出典: https://huggingface.co/KittenML/kitten-tts-2）

## 使い方

- 公式例: `pip install kittenml`。`from kittenml import KittenTTS`で読み込み、`m = KittenTTS("KittenML/kitten-tts-2")`として初期化する。内蔵音声は`m.generate("...", voice="WeatherPresenterCheerful")`、音声参照は`m.generate("...", reference="my_voice.wav")`で指定し、`soundfile`の`sf.write("output.wav", audio, m.sample_rate)`で保存する例がある。非英語テキストでは、英語向け正規化が数字や日付を書き換える場合があるため`normalize=False`を渡すようモデルカードが案内している。

## 変更履歴

- 2026-12-20: 初回登録
