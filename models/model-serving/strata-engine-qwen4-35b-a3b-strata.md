---
name: "Qwen4-35B-A3B for Strata"
genre: "model-serving"
url: "https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata"
model: "strata-engine/Qwen4-35B-A3B-Strata"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "投稿者はLoopで出力品質が約15～20%向上すると述べていますが、モデルカードの36プロンプト試験ではLoopの品質はほぼ同等で、M5 Maxでは生成速度が約3分の1低下したと記載されています。結果は限定された試験であり、一般的な性能向上は確認できません。Loopの対応条件はStrataの版・モデル構成・GPUに依存します。"
downloads: 1922010
likes: 1071
created: "2026-12-04"
updated: "2026-12-10"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/GaoShanZkk/status/2129196099558867213"]
fetched_at: "2026-12-15T07:53:08Z"
---

# Qwen4-35B-A3B for Strata

## 出来ること

- Strata向けにパックされたQwen4-35B-A3Bをローカル環境で実行できます。配布元は、各トークンで約30億のパラメータを使用し、モデルの一部をGPUメモリ、残りをコンピューターのメモリまたはドライブに置く構成と説明しています。画像入力用ファイルも配布されていますが、対応状況はStrataの版や実行環境によります。

## 目的・背景

- Qwen4-35B-A3Bを、元の全ウェイトより少ないGPUメモリでローカル実行できるよう、Compact・Balanced・Ultraの各パックを提供しています。配布者によれば、パックごとに元モデルとの近さと必要メモリが異なります。

## 収録ファイル

- モデルカードにはCompact（11.49 GB）、Balanced（22.64 GB）、Ultra（28.08 GB）の各パックと、各パックに必要なPLE検索テーブル（Q4 11.52 GB、より精密なQ8_0 21.76 GB）が記載されています。任意ファイルとしてMTPドラフト（約0.38 GB）、Loopアドオン（約0.15 GB）、画像入力用Visionファイル（約0.89 GB）も掲載されています。

## 実行条件

- 配布元は、GPUメモリ6 GBまたはメモリ16 GB以上のMacで起動すると説明しています。各パックの推奨GPUメモリはCompact 12 GB、Balanced 24 GB、Ultra 32 GBです。Qwen4-35B-A3Bの実行にはStrata 0.2.26以降が必要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの手順：Windows・Linux・Mac向けのStrataをインストールし、Qwen4-35B-A3Bと環境に合うパックを選択して起動します。ターミナルではインストール後に `strata launch` を実行して案内に従います。Loopは対応する構成で任意に有効化できますが、対応条件はStrataの版・モデル構成・GPUに依存します。Strataの設定資料にはLoopが利用できないリリースも記載されているため、投稿の「2 steps」を全環境共通の手順としては扱いません。

## 変更履歴

- 2026-12-15: 初回登録
