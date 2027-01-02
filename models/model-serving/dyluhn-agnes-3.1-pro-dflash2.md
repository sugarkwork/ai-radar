---
name: "Agnes-3.1-Pro-DFlash2"
genre: "model-serving"
url: "https://huggingface.co/Dyluhn/Agnes-3.1-Pro-DFlash2"
model: "Dyluhn/Agnes-3.1-Pro-DFlash2"
license: "apache-2.0"
downloads: 0
likes: 1
created: "2027-01-01"
updated: "2027-01-01"
flags: ["unverified"]
risk_notes: "速度や学習手順の数値は配布者の報告で、独立検証ではない。掲載された速度向上はDual Radeon AI PRO R9700とRadiance 2.13.0等の記載条件に限られ、他環境での再現性は未確認。SGLang利用には配布ページ記載のstream-meanパッチが必要。"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/rS_alonewolf/status/2139293124132278627"]
fetched_at: "2027-01-02T10:28:09Z"
---

# Agnes-3.1-Pro-DFlash2

## 出来ること

- Agnes-3.1-Pro向けのDFlash 2 speculative decoding用ドラフトモデル。配布ページによると、1回の並列forward passで最大7トークン分を提案し、ターゲットモデルが検証する。単体の言語モデルではなく、speculative decodingサーバー内で使う。

## 目的・背景

- 配布者は、Agnes-3.1-ProのチェックポイントにネイティブMTP重みが含まれないため、Qwen3.8-Flash-Next向けDFlash 2をAgnes向けに適合させたと説明している。対象層の対応を変更し、Agnesの自己ロールアウトを使ってドラフターを追加学習したとのこと。

## 収録ファイル

- 配布ページ記載では、標準Hugging Face BF16 safetensors形式のmodel.safetensors（81 tensors、約1.12 GiB）と、DFlash2DraftModel形式のconfig.jsonを収録。

## 実行条件

- Agnes-3.1-Proのターゲットチェックポイントと、対応するspeculative decodingサーバーが必要。配布ページはRadianceでの利用と、SGLang 1.0.1向けstream-meanパッチを適用した利用を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Radianceではrad-convertの--drafterに本モデルを指定し、対応するAgnes-3.1-Proの.radコンテナに追加する。SGLangでは配布ページ記載の1.0.1 stream-meanパッチを適用し、--speculative-draft-model-pathに本モデルを指定してAgnes-3.1-Proと組み合わせる。詳細なコマンド例と互換設定は配布ページを参照。

## 変更履歴

- 2027-01-02: 初回登録
