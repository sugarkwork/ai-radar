---
name: "Jeveration（Hugging Faceデモ）"
genre: "link-service"
url: "https://huggingface.co/spaces/linlinlinlinsdada/Jeveration"
pricing: "free"
pricing_detail: "Hugging Face公式資料では既存のZeroGPU Spaceは無料で利用可能。利用には日次GPU枠があり、未認証利用は1日2分、無料アカウントは5分と記載。"
signup_required: false
flags: ["unverified"]
risk_notes: "Spaceは確認時に「Running on Zero」と表示。ZeroGPUの利用には日次枠があり、公式資料では未認証利用は1日2分、無料アカウントは5分とされている。枠を超えた場合のこのSpace固有の扱いは確認できていない。H200で78ms・Janus-Pro-7B比最大122倍という数値は作者側の報告で、独立実測ではない。"
type: "link"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/mapte_fireball/status/2125210163040993704"]
fetched_at: "2026-12-28T03:21:42Z"
---

# Jeveration（Hugging Faceデモ）

## 目的

- ブラウザーからJeverationの画像生成・画像変換・画像の稠密予測を試すためのHugging Face Space。作者のモデルカードは、ローカル環境でGradioデモを起動する方法も掲載している。

## 何ができるか

- 作者のモデルカードによると、512×512の文からの画像生成、エッジマップまたは深度マップを条件にした画像生成、グレースケール画像の着色、anime・ghibli・watercolorへのスタイル変換、セグメンテーション・深度・表面法線の予測に対応。入力プロンプトと指示は英語と記載されている。Spaceの現在の実行状態は「Running on Zero」。

対応言語: 画像生成のプロンプト・指示は英語。（出典: https://huggingface.co/linlinlinlinsdada/Jeveration）
日本語対応: モデルカードにはプロンプトと指示は英語と明記されている。日本語入力への対応は確認できない。（出典: https://huggingface.co/linlinlinlinsdada/Jeveration）

## 料金

- Hugging Face公式資料では既存のZeroGPU Spaceは無料で利用できるとされる。日次GPU枠があり、未認証利用は1日2分、無料アカウントは5分。

## 登録の要否

- Hugging Face公式資料はZeroGPU Spaceの未認証利用枠を案内しているため、利用にアカウント登録は必須ではない。未認証利用の日次枠は1日2分。

## 変更履歴

- 2026-12-28: 初回登録
