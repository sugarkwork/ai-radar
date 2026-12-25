---
name: "SenseNova Loop-9B Official Release: Deeper Computation with Fewer Parameters"
genre: "article"
url: "https://sensetime.com/en/news/sensenova-loop-9b-release-20261118-1435"
published: "2026-11-17"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/Romka2x/status/2123561098360094781"]
fetched_at: "2026-12-25T07:27:17.731221+00:00"
---

# SenseNova Loop-9B Official Release: Deeper Computation with Fewer Parameters

## テーマ

- SenseTimeによる9B級マルチモーダルモデルの正式版解説。中間層の重み共有と反復計算、低メモリ環境への配置、Transformers・LightLLM・SGLang・vLLMの利用例を掲載。

## 著者の主張

- 公式記事によると、32層のうち層4〜27を2回実行し、1回のforwardで56層分の計算を行う。テキスト・画像入力とテキスト出力、最大512Kトークンの文脈を説明。著者評価ではNL2Repoが41.36、AIDABenchが65.31。4ビット重みと8ビットKVキャッシュでは256K文脈に約15 GiBのGPUメモリが必要と見積もる。Transformersの例ではCUDA対応PyTorchとtransformers==5.18.0、accelerate、safetensorsを用い、enable_thinkingで思考モードを切り替える。

## 裏取り・注意点

- 公式記事と同名の公式GitHub READMEで構造・設定例・報告値を照合。評価値とメモリ値は提供者の報告で、独立実測ではない。依存環境の検証記載はPreview版についてのもの。配備例もPreview由来で、記事は正式版のエンジン設定更新予定を記載する。記事掲載のvLLM PR #64832については非量子化テキスト推論のみ対応し、AWQ低メモリ構成は非対応と明記。trust_remote_code=Trueはカスタム実装を読み込む設定。複雑なツール指示や長期タスクでは誤りが残り得ると著者は説明する。公開日は記事本文の表示に従った。ニュース一覧では2026-11-18と表示される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- SenseTime公式記事 https://sensetime.com/en/news/sensenova-loop-9b-release-20261118-1435
公式README https://github.com/OpenSenseNova/SenseNova-Loop
公式ニュース一覧 https://www.sensetime.com/en/news

## 変更履歴

- 2026-12-25: 初回登録
