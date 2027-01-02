---
name: "Open Source Text to Speech: The Best Models by License, Size and Speed"
genre: "tts-audio"
url: "https://www.testmuai.com/blog/open-source-text-to-speech/"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "CPU比較は記事の著者らが2026-12-28に記載の条件で行った結果で、独立した追試は未確認。対象は英語30文・特定のCPUと設定であり、音声の自然さは測定していない。投稿にある「ローカルTTSは無料・低遅延・プライバシー面で有利」「商用音声の方が感情表現に優れる」という一般化は、記事の比較結果だけでは確認できない。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/NikolaiHri60143/status/2139189001215172888"]
fetched_at: "2027-01-02T04:17:21.426685+00:00"
---

# Open Source Text to Speech: The Best Models by License, Size and Speed

## テーマ

- オープンソース系TTSを、ライセンス、対応言語、モデル規模、CPU実行、読み上げ間違いの観点から比較する記事。Kokoro-82M、Piper、KittenTTS 2 nano、Pocket TTS、Qwen3-TTSなどを用途別に説明し、数字・日付・価格の読み方を確認する30文のテスト方法も掲載している。

## 著者の主張

- 著者らは、CPU利用の候補としてKokoro-82M、Piper、KittenTTS 2 nano、Pocket TTSを挙げ、NVIDIA GPUを使う構成にはQwen3-TTSを案内している。記事では、Ryzen 7 7735HS、GPUなし、4スレッドなどの条件で2026-12-28に比較し、テスト対象の5エンジンはいずれも実時間より速く処理したと報告。PiperとeSpeak NGが速く、KittenTTS 2 nanoが30文中14文で人が意図した読み方に一致したとしている。著者らは、自然さや表現力をこのテストで測定していないこと、処理時間は他作業の影響を受けたことも明記している。

ライセンスについては、コード・重み・個別の音声・依存パッケージをそれぞれ確認するよう説明。記事の記述では、活動中のPiperはGPL-3.0で音声ごとに条件が異なり、kokoro-onnxの通常のテキスト前処理依存にはGPL-3.0の部品が含まれる。Kokoro-onnxはPython 3.14で記事内テストを通過したと著者らが報告している。Chatterboxは2026年8月時点で保守終了とREADMEに記載され、音声にはウォーターマークが入ると説明されている。

記事は、数字・日付・単位の読み上げはテキスト前処理に左右されるため、入力を読み上げたい語句に直すか、数値展開を行う前処理へ切り替える方法を提示している。

## 裏取り・注意点

- 記事本文で確認できた公開日は2026-12-28。比較結果は記事の著者らによる測定として記載され、独立した再現や別環境での実行は確認していない。対象文は米国英語で、自然さ・感情表現の優劣を測る評価ではないため、用途や言語、ハードウェアが異なる場合の性能・品質は記事から確定できない。

記事が紹介するkokoro-onnxのPython 3.14動作は著者らのテスト報告として扱う。GitHub上のパッケージメタデータにはPython要件が「>=3.10,<3.14」と表示されており、記事のテスト報告と公開メタデータに食い違いがある。配布版や更新時点の差を特定できないため、3.14対応を一般的な利用条件として断定しない。

Chatterboxの保守終了は公式READMEにも明記されている。記事の測定・ライセンス説明は掲載時点の情報として参照し、導入前に対象版の公式資料と個別音声の条件を確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文（公開日、比較条件・結果、各TTSの説明）：https://www.testmuai.com/blog/open-source-text-to-speech/

kokoro-onnxの公式リポジトリ：https://github.com/thewh1teagle/kokoro-onnx

kokoro-onnxのPython要件を示す公式パッケージメタデータ：https://github.com/thewh1teagle/kokoro-onnx/blob/main/pyproject.toml

Chatterbox公式README（2026年8月時点の保守終了、アーカイブとして公開継続）：https://github.com/resemble-ai/chatterbox

## 変更履歴

- 2027-01-02: 初回登録
