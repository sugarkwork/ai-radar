---
name: "Cohere Transcribe 2 MLX (8bit)"
genre: "other"
url: "https://huggingface.co/mlx-community/cohere-transcribe-2.0-8bit"
model: "mlx-community/cohere-transcribe-2.0-8bit"
license: "apache-2.0"
downloads: 4978
likes: 5
created: "2026-12-07"
updated: "2026-12-07"
flags: ["unverified"]
risk_notes: "投稿では会社向けの会議録音文字起こしとして紹介されているが、このMLX版を企業環境で運用した際の適合性や性能は確認されていない。公式資料は話者識別と翻訳に非対応と説明している。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ZhongRichard/status/2132015414552993867"]
fetched_at: "2026-12-27T05:38:54.003103+00:00"
---

# Cohere Transcribe 2 MLX (8bit)

## 出来ること

- 音声を文字起こしするMLX向け8bit変換版。配布者のモデルカードには14言語の認識、自動言語検出、clean/verbatim出力、単語単位のタイムスタンプが記載されている。元のCohere資料によると、文字起こし対象言語は英語、フランス語、ドイツ語、イタリア語、スペイン語、ポルトガル語、ギリシャ語、オランダ語、ポーランド語、中国語（標準中国語）、日本語、韓国語、ベトナム語、アラビア語。音声の翻訳と話者識別には対応しない。

## 目的・背景

- 投稿者は会社向けAIモデル一覧の一つとして、会議録音の文字起こし用途を挙げている。これは投稿者による用途の紹介であり、この変換版を会社環境で運用した実績を示すものではない。

## 収録ファイル

- Hugging Faceの配布ページにあるCohere Transcribe 2のMLX変換重み。モデルカードでは、エンコーダーとデコーダー層をgroup size 64で8bit affine量子化し、単語タイミング用の2つのheadはfloat32のままと説明されている。掲載サイズは2.57 GB。ライセンスはApache 2.0。

## 実行条件

- MLX向けの配布物。モデルカードの手順ではmlx-audioをGitHubからインストールし、`mlx_audio.stt`からロードして実行する。Cohere Transcribe 2対応は2026-12-07にmlx-audioへマージされたが、配布ページ確認時点ではPyPIリリース未収録と記載。Apple Silicon以外の環境での実行条件はこの配布ページから確認できない。

対応言語: 音声認識は英語、フランス語、ドイツ語、イタリア語、スペイン語、ポルトガル語、ギリシャ語、オランダ語、ポーランド語、中国語（標準中国語）、日本語、韓国語、ベトナム語、アラビア語の14言語。（出典: https://docs.cohere.com/docs/transcribe）
日本語対応: 日本語音声の認識に対応するとCohere公式資料が明記。（出典: https://docs.cohere.com/docs/transcribe）

## 使い方

- 配布ページの例では、`pip install -U "mlx-audio @ git+https://github.com/Blaizzy/mlx-audio.git"`でmlx-audioを導入し、`from mlx_audio.stt import load`、`load("mlx-community/cohere-transcribe-2.0-8bit")`でモデルを読み込む。`model.generate("audio.wav", language="en", transcript_mode="clean", word_timestamps=True)`のように音声ファイル、言語、出力モード、タイムスタンプ設定を指定する。`language="auto"`も指定できるが、このMLX版は自動検出した言語名を返さない。35秒を超える音声は静かな区間で分割され、短い音声では言語指定が推奨される。

## 変更履歴

- 2026-12-27: 初回登録
