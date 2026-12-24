---
name: "Ideogram 4.6 dev 3-Step Distillation LoRA"
genre: "image-gen"
url: "https://huggingface.co/lvladikov/Ideogram-4.6-dev-Distill-3steps-eDMD-LADD-LoRA"
model: "lvladikov/Ideogram-4.6-dev-Distill-3steps-eDMD-LADD-LoRA"
license: "other"
flags: ["unverified"]
risk_notes: "作者は37件のプロンプト等を使った比較と、単一GPUで1824×1024画像の生成が12ステップ版より2.9倍速かったという結果を報告している。これらは作者の記述であり、独立検証ではない。ライセンスはベースモデルのIdeogram 4.6 Non-Commercial Model Agreementを継承するとページに記載されている。商用利用の収益条件やAPI・ホスティング提供の制限を含め、利用前に配布ページのLICENSEとNOTICEを確認すること。"
downloads: 904
likes: 19
created: "2026-12-18"
updated: "2026-12-21"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/SD_Tutorial/status/2135668688724602958"]
fetched_at: "2026-12-24T06:08:58.126407+00:00"
---

# Ideogram 4.6 dev 3-Step Distillation LoRA

## 出来ること

- Ideogram 4.6 dev向けのLoRA。作者の説明では、標準の12ステップに対して3ステップでのテキスト画像生成と画像編集に対応する。Diffusers用のLoRA、ComfyUI用のLoRA、ローカルComfyUIおよびComfy Cloud向けの生成・編集ワークフローが掲載されている。

## 目的・背景

- 作者はeDMDとLADD系の手法で、ベースモデルの12ステップ出力を目標に3ステップへ蒸留したと説明している。18,000件の学習サンプルと12種類の解像度で最終版を学習したという説明も作者による報告。作者自身の37件のテストプロンプト等での比較結果や2.9倍の生成時間短縮も、配布者の報告として扱う。独立した再現・実測結果は確認していない。

## 収録ファイル

- Diffusers向けLoRA（PEFT形式）、ComfyUIの標準Load LoRA向けLoRA、テキスト画像生成・画像編集用のローカルおよびクラウドワークフロー、チェックポイント情報のMarkdown、LICENSE、NOTICEを掲載。作者は両LoRAファイルが最終チェックポイントchk00018000に対応すると記載している。

## 実行条件

- Diffusersでは作者の手順にgit版diffusers、transformers 5.18.0以上、編集時のsnapbackにopencv-pythonが必要。作者の例はbf16でベースモデル ideogram-ai/Ideogram-4.6-dev を読み込みCUDAへ転送し、LoRA強度1.0、3ステップ、guidance_scale=1.0で実行する。ComfyUIでは作者掲載ワークフローのbf16モデル・テキストエンコーダー、Load LoRA強度1.0、Ideogram 4 Schedulerの3ステップ設定を使用する。配布ページはベースモデルのライセンス条件を引き継ぐとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Diffusersではベースモデルを読み込み、配布ページ記載のLoRAを読み込んで、生成時にnum_inference_steps=3、guidance_scale=1.0を指定する。画像編集ではreference_imagesに参照画像を渡す。ComfyUIでは用途に合う掲載ワークフローを読み込み、対応するLoRAを利用する。詳細なコードと設定は配布ページのQuick Startを参照。

## 変更履歴

- 2026-12-24: 初回登録
