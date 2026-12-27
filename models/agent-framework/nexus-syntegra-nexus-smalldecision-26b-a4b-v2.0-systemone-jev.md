---
name: "Nexus SmallDecision 26B A4B v2.0 SystemOne Jev"
genre: "agent-framework"
url: "https://huggingface.co/nexus-syntegra/Nexus-SmallDecision-26B-A4B-v2.0-SystemOne-Jev"
model: "nexus-syntegra/Nexus-SmallDecision-26B-A4B-v2.0-SystemOne-Jev"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "日本語を含む対応言語はモデルカードで明示されていない。RTX 5090での速度や精度・校正値は配布者が記載した評価で、独立検証ではない。配布者は公開スコアが設定選定に使われたため楽観的な可能性があること、実データでの校正を測っていないこと、選択肢キー名や指示文の小変更で回答が変わることを記載している。"
downloads: 212
likes: 2
created: "2026-11-21"
updated: "2026-12-07"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/TiagerBao/status/2131961567730438405"]
fetched_at: "2026-12-27T04:53:37.749222+00:00"
---

# Nexus SmallDecision 26B A4B v2.0 SystemOne Jev

## 出来ること

- テキストで与えた状態と型付き質問に対し、回答候補ごとの確率を返すモデル。二択、最大255個の選択肢、最大10段階のスコアに対応するとモデルカードに記載されている。回答用トークン位置の次トークン分布を候補トークンに限定して正規化し、1回のforward passで読む設計。文章を逐次生成しない。主な用途例として意図分類、レビュー判定、ツール選択を挙げている。

## 目的・背景

- ソフトウェア上の分類・選択判断を、生成したJSONの後処理ではなく、候補別確率の読み出しで行うことを狙ったモデル。モデルカードによると、nvidia/Gemma-4-26B-A4B-NVFP4を基にLoRAアダプターを統合し、回答スロット向けに学習した。配布者はRTX 5090上の計測として、単一クライアント時の中央値55.6ms、16クライアント時24.7 req/sを掲載している。これらは配布者の評価条件に基づく報告値。

## 収録ファイル

- モデルカードのファイル一覧には、統合済み重みのsafetensors 2分割、設定・トークナイザー関連ファイル、release_manifest.json、nexus_systemone/推論パッケージ、SHA256SUMS、Apache-2.0のLICENSEが記載されている。カードは別途、15.0GBのIQ4_XS-dyn等のGGUF量子化版が公開されていると説明している。

## 実行条件

- 配布者のvLLM利用例はvLLM 0.30、VLLM_BATCH_INVARIANT=1、--max-num-seqs 96、--max-model-len 32768で、NVFP4設定はhf_quant_config.jsonから読み込むため--quantization指定なし。モデルは予約トークンを含む専用レイアウトと、それを組み立て回答を読むruntimeを必要とすると説明されている。モデルカードにはstandalone runtimeがnexus_systemone/にあると記載。記載された速度計測はRTX 5090を使用。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 状態テキストと質問を専用の予約トークン形式で入力し、<ans>位置の次トークン確率を質問に許された回答トークンに限定して読む。3,000トークン以下のテキスト要求では状態と質問を2回記述するread twice形式、それを超える場合はstate firstで1回記述するとモデルカードにある。通常の文章生成モデルとして使うのではなく、配布runtimeで要求を整形して回答分布を解釈する。

## 変更履歴

- 2026-12-27: 初回登録
