---
name: "Qwen4-35B-A3B Uncensored DeepSeek-distilled Enpitsu JA v2"
genre: "other"
url: "https://huggingface.co/soyaakinohara/Qwen4-35BA3B-Uncensored-Deepseek-distilled-enpitsu-ja-v2"
model: "soyaakinohara/Qwen4-35BA3B-Uncensored-Deepseek-distilled-enpitsu-ja-v2"
license: "apache-2.0"
downloads: 15
likes: 6
created: "2026-12-14"
updated: "2026-12-15"
flags: ["unverified"]
risk_notes: "日本語品質や長文ループ抑制の効果は、モデルカード記載の作者による内部評価に基づき、独立した人手評価・外部ベンチマークで確認されていません。カード自身も50プロンプトのLLM評価を相対比較と説明しています。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/soyaakinohara6/status/2132630915855876178"]
fetched_at: "2026-12-15T15:26:28+00:00"
---

# Qwen4-35B-A3B Uncensored DeepSeek-distilled Enpitsu JA v2

## 出来ること

- モデルカードは、日本語の中国語文字混入や翻訳調、助詞の誤りを減らす目的で調整したモデルと説明しています。Thinking ON/OFFの両モードやツール呼び出しに対応すると作者は述べています。50件の日本語プロンプトを用いた内部評価では、推奨設定と組み合わせた条件の中国語混入が2/50、総合評価が7.42/10と報告されています。これは作者による評価結果で、独立実測ではありません。

## 目的・背景

- 作者は、日本語の自然さを改善し、中国語の混入や翻訳調を抑えるため、Enpitsu-JA-v2を基にオンポリシーDPOで調整したと説明しています。モデルカードによると、DeepSeek v4.1 Flashで応答を編集し、2,000組の選好データを作成したとのことです。

## 収録ファイル

- Safetensors形式のモデルです。GGUF量子化版は別の配布ページとして案内されています。

## 実行条件

- モデルカード記載の学習環境はRTX 5060 Ti 16GBを2枚、Core i9-12900KF、RAM 80GB、WSL2 Ubuntuです。推奨推論設定はThinking OFFでtemperature=0.65、top_p=0.88、top_k=20、min_p=0.04、presence_penalty=0.4、penalty_last_n=128、Thinking ONでtemperature=0.7、top_p=0.90、top_k=20、min_p=0.04、presence_penalty=0.8、penalty_last_n=128です。これらの条件・効果はモデル作者の記載です。

対応言語: モデルカードのページ表示ではJapaneseとEnglishのタグが付いています。利用可能な入力・出力言語の仕様として明示された言語一覧は確認できません。（出典: https://huggingface.co/soyaakinohara/Qwen4-35BA3B-Uncensored-Deepseek-distilled-enpitsu-ja-v2）
日本語対応: 日本語の品質改善を目的とした調整と、日本語プロンプトによる作者の内部評価が記載されています。日本語対応は作者の説明・評価に基づき、独立検証ではありません。（出典: https://huggingface.co/soyaakinohara/Qwen4-35BA3B-Uncensored-Deepseek-distilled-enpitsu-ja-v2）

## 使い方

- モデルカードの推奨サンプリング設定を利用して評価・推論するよう案内されています。Thinking OFFは日本語の自然さを重視する場合、Thinking ONは推論やエージェント用途向けとして説明されています。推論エンジンによってpresence_penaltyやpenalty_last_nの設定方法が異なる場合があると記載されています。

## 変更履歴

- 2026-12-15: 初回登録
