---
name: "Train Inkling 2 Small and GLM-5.3-Flash for free: Personalize your LLM at scale"
genre: "article"
url: "https://fireworks.ai/blog/train-inkling-2-small-and-glm-5.3-flash-for-free"
published: "2026-12-07"
flags: ["unverified"]
risk_notes: "無料訓練の対象は Inkling 2 Small と GLM-5.3-Flash、記事記載の期限は2027-01-07。無料の適用条件やアカウント・支払い手段の要否はブログ本文で確認できない。推論は無料対象とされておらず、FireworksのSMI資料ではベースモデルのサーバーレス価格でトークン課金と説明されている。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135250621507019039"]
fetched_at: "2026-12-22T08:31:42.677219+00:00"
---

# Train Inkling 2 Small and GLM-5.3-Flash for free: Personalize your LLM at scale

## テーマ

- スキルファイルに記述した振る舞いを、合成データと教師ありファインチューニング（SFT）でLoRAアダプターへ反映するFireworks AIの実験例。

## 著者の主張

- Fireworks AIは、CavemanとPEP 8の2スキルでデータ生成・選別、SFT、未見の質問での評価を実施したと報告している。記事では、各スキルの評価結果はプロンプトにスキルを含めたベースモデルと近く、入力トークンを削減できたとする。推論費用の51%・42%削減はトークン数などからの推定値で、請求記録に基づく実測ではない。評価は各スキル16問で、記事自身も小規模で実行ごとに変動すると説明している。

## 裏取り・注意点

- ブログは、GLM-5.3-Flashにスキル付きの質問を与えて候補回答を生成し、スキルのチェックに通った回答を残してSFTに使い、スキルファイルなしで新しい質問を評価する流れを説明している。独自スキルで試す場合は公式cookbookとFireworks training skillsを使い、無料訓練にはTraining SDK 1.2.44以降が必要と記載。公式Agent Skills資料ではPython SDKとFIREWORKS_API_KEYが必要で、cookbook例の実行にはPython 3.11以降が必要とされる。SMI資料では対応ベースモデルにGLM 5.3 Flashが含まれ、推論はベースモデル価格でトークン課金。記事の実験結果・時間・費用はFireworks AIの報告であり、ここで独立再現はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Fireworks AI公式ブログ（公開日 2026-12-07）: https://fireworks.ai/blog/train-inkling-2-small-and-glm-5.3-flash-for-free
公式Agent Skills資料: https://docs.fireworks.ai/fine-tuning/agent/use-with-coding-agents
公式SMI資料: https://docs.fireworks.ai/serverless/specialized-model-inference/overview

## 変更履歴

- 2026-12-22: 初回登録
