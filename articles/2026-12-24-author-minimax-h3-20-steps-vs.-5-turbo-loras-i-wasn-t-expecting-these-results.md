---
name: "MiniMax H3: 20 Steps vs. 5 + Turbo LoRAs — I Wasn’t Expecting These Results"
genre: "article"
url: "https://www.reddit.com/r/StableDiffusion/comments/1ys9pai/minimax_h3_20_steps_vs_5_turbo_loras_i_wasnt/"
published: "2026-12-24"
flags: ["unverified"]
risk_notes: "unverified。速度と品質は投稿者の報告。比較ではカスタム音声を使用しており、生成音声の品質は評価できない。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/aiaicreate/status/2136111219342033008"]
fetched_at: "2026-12-25T01:39:21.773031+00:00"
---

# MiniMax H3: 20 Steps vs. 5 + Turbo LoRAs — I Wasn’t Expecting These Results

## テーマ

- MiniMax H3の20ステップ・LoRAなしの生成と、低ステップTurbo LoRAを使用した生成を比較。投稿者は同じシード、プロンプト、参照素材、音声を使用し、LoRA、ステップ数、必要に応じてサンプラーを変更した。

## 著者の主張

- 投稿者によると、Singularity Ref2VA v1.3 int8、1280×704、アップスケールなし、RTX 5090で比較したところ、4ステップLoRAの速度はほぼ同程度で、2ステップは高速だった。Self-Refineを4ステップで試す際は曲線を [[0.0,0.0],[0.25,1.0],[0.75,1.0],[1.0,0.0]]、最大サブステップを3に設定し、ステップ1と2に各3回の補正が入ったと報告している。DMADでの試行では約3分追加されたという。

## 裏取り・注意点

- 投稿本文で比較条件と設定値を確認。著者は別途、RTX 3080 Ti 12GB・RAM 32GBでDMADの2パス処理を試し、約15分と約20分を要したと述べる。Q5 GGUFを使用したという。これらは著者の環境での報告。公式MiniMax資料はRef2VAを参照画像・動画・音声とテキストから映像・音声を生成する方式として説明している。投稿者は返信で比較動画にカスタム音声を使用したと明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Reddit投稿（u/Cheap_Credit_3957）と同投稿の公開JSON。モデル種別の確認にはMiniMaxAI公式モデルカードを参照。

## 変更履歴

- 2026-12-25: 初回登録
