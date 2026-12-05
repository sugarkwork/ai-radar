---
name: "Hugging Face Spaces ZeroGPU 公式ドキュメント"
genre: "model-serving"
url: "https://huggingface.co/docs/hub/en/spaces-zerogpu"
pricing: "freemium"
pricing_detail: "ZeroGPU Spaceは無料で利用可能。無料アカウントには日次GPU利用枠があり、PRO・Team・Enterpriseにはより大きい枠がある。対象有料プランでは枠超過後に前払いクレジットを利用でき、GPU時間10分あたり$1。Spaceのホスト条件・上限はアカウント種別によって異なる。"
signup_required: false
flags: []
type: "link"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2119689954884219075"]
fetched_at: "2026-11-23T17:15:56+00:00"
---

# Hugging Face Spaces ZeroGPU 公式ドキュメント

> 出典の確認日時: 2026-11-23 17:15 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 目的

- Hugging Face Spacesで共有GPUを必要時に割り当て、利用後に解放するZeroGPUの仕組みと、利用・ホスト方法を説明する公式ドキュメント。

## 何ができるか

- 既存のZeroGPU Spacesを利用し、またはGradio SDKのSpaceをホストできる。ドキュメントでは `@spaces.GPU` デコレータによるGPU関数の指定、ルートモジュールレベルでのモデルのCUDA配置、標準60秒または指定・動的な関数実行時間、large（48GB）とxlarge（96GB）のGPUサイズを説明している。ZeroGPUはGradio SDKに対応し、`torch.compile` は非対応と記載されている。これらはドキュメント上の仕様・手順であり、個別Spaceでの動作を独立実測したものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 料金

- 既存ZeroGPU Spacesの利用とZeroGPUハードウェアは無料と記載されているが、日次GPU利用枠とキュー優先度はアカウント種別により異なる。PRO・Team・Enterpriseは日次枠を超えて前払いクレジットを利用でき、料金はGPU時間10分あたり$1。Spaceのホスト数上限や利用条件もアカウント種別で異なる。

## 登録の要否

- 既存のZeroGPU Spacesは全ユーザーが無料で利用可能と記載され、利用のためのアカウント登録は必須とはされていない。自身のZeroGPU Spaceをホストする場合はHugging Faceアカウントが必要で、無料個人アカウントは確認済みメールアドレスとアカウント作成後30日以上などの条件がある。

## 変更履歴

- 2026-12-05: 初回登録
