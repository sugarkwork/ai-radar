---
name: "LongCat-2.5-W4A4"
genre: "model-serving"
url: "https://huggingface.co/meituan-longcat/LongCat-2.5-W4A4"
model: "meituan-longcat/LongCat-2.5-W4A4"
license: "mit"
downloads: 936
likes: 3
created: "2026-11-04"
updated: "2026-11-10"
flags: ["unverified"]
risk_notes: "利用例はOpenAI Pythonクライアントとmodel_nameを受け取るコードを示すが、接続先やクライアント初期化、必要なサーバー設定・ハードウェア条件はこのREADMEの利用例だけでは特定できない。READMEはNPU展開先としてSGLang-FluentLLMを案内しているが、その手順はここでは確認していない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/NFT_Chen/status/2119810010415018299"]
fetched_at: "2026-12-15T08:37:29Z"
---

# LongCat-2.5-W4A4

## 出来ること

- 配布元READMEは本モデルを、視覚理解とエージェント型コーディングを組み合わせたネイティブマルチモーダルMoEとして説明し、複雑なコードベース開発、プロジェクト構築、クリエイティブデザイン、3Dタスクを用途例に挙げる。LongCat-2.5-W4A4ではエキスパート重みと活性値にW4A4量子化を適用し、国内AIアクセラレーターでのネイティブINT4計算を可能にすると説明している。これらは配布元の説明・評価であり、独立した実測結果ではない。

## 目的・背景

- 配布元の説明では、W4A4版はLongCat-2.5の量子化モデルで、FlatQuant風の学習可能変換、重み配置やprefill/decodeパイプラインの最適化などを使う。README掲載の性能比較はW8A8 MoEベースラインとのオンライン負荷試験等に基づく配布元報告であり、測定環境や別環境での再現性はここでは確認していない。

## 収録ファイル

- Hugging Faceの対象リポジトリにはREADME.md、LICENSE、chat_template.jinja、config.json等が掲載され、配布元ページはモデルをSafetensorsとして表示している。READMEはモデル重みをMIT Licenseで公開すると記載する。

## 実行条件

- READMEはNPUプラットフォームでの展開を案内し、詳細先としてSGLang-FluentLLMを示す。掲載の利用例はOpenAI Pythonクライアントを使うが、サーバー接続設定、依存パッケージのバージョン、最低ハードウェア要件は同例に明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEのModel Usage例では、OpenAI Pythonクライアントのchat.completions.createにmodel_name、messages、toolsを渡し、extra_body.chat_template_kwargsでenable_thinkingとsave_history_reasoning_contentを設定する。READMEはenable_thinking=Trueを推論内容の保持と併用する例、Falseをトークン効率を重視する設定として説明している。例には画像を含むユーザーメッセージと関数ツール呼び出しも記載される。接続先・クライアント初期化など、実行に必要な全設定は例だけでは分からず、動作は独立検証していない。

## 変更履歴

- 2026-12-15: 初回登録
