---
name: "NemoChonk Nano 95B-A7B Preview Strata"
genre: "model-serving"
url: "https://huggingface.co/strata-engine/NemoChonk-Nano-95B-A7B-Preview-Strata"
model: "strata-engine/NemoChonk-Nano-95B-A7B-Preview-Strata"
license: "other"
flags: ["unverified"]
risk_notes: "長コンテキストのプリフィル修正効果は対象モデルカードでは確認できない。速度・品質の数値は配布者の測定。モデルの重みはMistral公式配布ではない。"
downloads: 0
likes: 220
created: "2026-12-18"
updated: "2026-12-19"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2136239504696516849"]
fetched_at: "2026-12-25T03:07:19+00:00"
---

# NemoChonk Nano 95B-A7B Preview Strata

## 出来ること

- MistralのNemoChonk Nano PreviewをStrataでローカル推論するための量子化パック。95.2Bパラメータのうち、トークンごとに6.7Bが有効。配布者によると、任意のVisionファイルで画像入力、DMTP5ファイルでドラフト生成を利用できる。

## 目的・背景

- 使用中のエキスパートをGPUに置き、残りをシステムRAMまたはストレージに配置する構成向け。Ultraは元の重みに近い精度を重視し、Compactはメモリ使用量を抑える。配布者のGolden-36評価では、5,760トークンに対する元モデルとのTop-1一致率がUltra 98.25%、Compact 94.58%だった。

## 収録ファイル

- NemoChonk-Nano-95B-A7B-Ultra.strataは50.70 GB、NemoChonk-Nano-95B-A7B-Compact.strataは38.15 GB。任意のNemoChonk-Nano-95B-A7B-DMTP5.strataは1.08 GB、NemoChonk-Nano-95B-A7B-Vision.strataは1.74 GB。モデルカードに各ファイルのSHA-256が掲載されている。

## 実行条件

- Strata 0.2.35以降が必要。最低構成はCompactがVRAM 10 GB＋RAM 32 GB、UltraがVRAM 10 GB＋RAM 48 GB。推奨構成はCompactがVRAM 12 GB＋RAM 32 GB、UltraがVRAM 16 GB以上＋RAM 48 GB。Windows、Linux、Mac向けの導入手順がある。モデルの重みにはMistral独自ライセンスが適用される。配布者の説明では、Model-as-a-Service事業を営む企業、または12か月の売上が10億米ドルを超える企業には別途商用ライセンスが必要。適用条件の詳細はライセンス本文を確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの案内に従ってStrataを導入し、strata launchを実行してNemoChonk-Nano-95B-A7Bとパックを選ぶ。手動取得する場合は、hf downloadで対象リポジトリとUltraまたはCompactのファイル名を指定する。必要に応じてDMTP5、Visionも指定し、--local-dir modelsで保存する。

## 変更履歴

- 2026-12-25: 初回登録
