---
name: "Tencent Hy4-base"
genre: "model-serving"
url: "https://huggingface.co/tencent/Hy4-base"
model: "tencent/Hy4-base"
license: "other"
downloads: 1851
likes: 14
created: "2026-11-18"
updated: "2026-12-10"
flags: ["unverified"]
risk_notes: "ベンチマーク値は配布者の評価結果で、独立実測ではない。モデルカードは合成指示データへの中間学習によりfew-shot評価の回答形式が崩れ、スコアに影響する場合があると説明している。Tencent Hy Licenseには大規模MaaS向けの追加条件があるため、利用前にLICENSE全文を確認すること。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2124155888403657124"]
fetched_at: "2026-12-26T14:04:53.183259+00:00"
---

# Tencent Hy4-base

## 出来ること

- Tencentの説明では、テキスト・画像・動画フレームを扱う770BパラメータのMoE基盤モデル。言語バックボーンは1トークンあたり49Bを活性化し、コンテキスト長は最大1,048,576トークン。事前学習済みのbaseモデルで、指示調整済みチャットモデルではない。

## 目的・背景

- Tencent Hy Teamが公開したHy4系列の事前学習済み重み。追加のポストトレーニングを行う土台として利用できる。配布者はfew-shot評価の結果を掲載しているが、評価値はTencentによる報告であり、独立検証値ではない。

## 収録ファイル

- Hugging FaceのモデルリポジトリにSafetensors形式の重みと設定ファイル等を掲載。モデルページの表示は771B parameters、BF16およびF32。投稿者は重みインデックス記載として約1.54 TBと述べているが、ページ本文で容量値そのものは確認できなかった。

## 実行条件

- モデルカードはvLLMまたはSGLangでのデプロイ例を掲載し、GPUを使うDocker実行例ではtensor parallel size 8を指定している。770B規模の重みを扱うため、実際に必要なGPUメモリ・台数や実用的な構成は環境依存で、ここでは独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では、vLLMまたはSGLangでサーバーを起動し、OpenAI互換APIから呼び出す。baseモデルは指示調整済みチャットモデルではないため、カード記載のチャット例の適用対象を混同しないこと。ポストトレーニング手順は別途finetuning guideを参照する。

## 変更履歴

- 2026-12-26: 初回登録
