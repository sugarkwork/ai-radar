---
name: "pi-H3 Demo（Lakonik）"
genre: "video-gen"
url: "https://huggingface.co/spaces/Lakonik/pi-H3"
pricing: "freemium"
pricing_detail: "SpaceはZeroGPU上で稼働。Hugging Face公式資料では既存ZeroGPU Spaceは無料利用可能だが、日次GPU枠はアカウント種別により異なる。未認証は共有枠2分、無料アカウントは5分、PROは40分。PRO等は枠超過後にプリペイドクレジットを使える。"
signup_required: false
flags: []
type: "link"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/HanshengCh/status/2124361156966130031"]
fetched_at: "2026-12-26T19:12:53Z"
---

# pi-H3 Demo（Lakonik）

## 目的

- Lakonikのpi-H3動画生成デモ。Spaceページ上で実行中と表示され、ZeroGPUで稼働している。

## 何ができるか

- pi-H3はMiniMax H3向けの2/4ステップアダプター。公式モデルカードによるとテキスト、先頭フレーム、末尾フレームの条件付けに対応し、動画フレームを直接予測するDWD版はVAEデコーダーを省略する設計。Spaceはデモ入口で、ComfyUI向け手順・ワークフローは公式ComfyUI-piFlowリポジトリに掲載されている。投稿者は更新でBF16 Sol-Attnに切り替え、旧INT8版で2ステップ品質が低下していたと述べている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 料金

- Space利用は無料枠あり。ZeroGPUの利用枠を超えた場合の有料クレジット利用条件はアカウント種別による。

## 登録の要否

- Hugging Face公式ZeroGPU資料では未認証利用にも日次共有枠があるため、アカウント登録は必須ではない。

## 変更履歴

- 2026-12-26: 初回登録
