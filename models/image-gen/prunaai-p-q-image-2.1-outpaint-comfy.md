---
name: "P-Q-Image-2.1-Outpaint-Comfy"
genre: "image-gen"
url: "https://huggingface.co/PrunaAI/P-Q-Image-2.1-Outpaint-Comfy"
model: "PrunaAI/P-Q-Image-2.1-Outpaint-Comfy"
license: "other"
flags: ["unverified"]
risk_notes: "配布元はQwen Research License Agreementに従うと記載しています。商用利用を含む利用・再配布条件は同ライセンスと必要な基盤モデルの規約を確認してください。品質や他の環境での再現性は独立検証していません。"
downloads: 406
likes: 9
created: "2026-12-22"
updated: "2026-12-22"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Machinedelusion/status/2135942792266309740"]
fetched_at: "2026-12-25T00:00:00+09:00"
---

# P-Q-Image-2.1-Outpaint-Comfy

## 出来ること

- Qwen-Image-2.1向けLoRAで、写真の外側にキャンバスを広げ、追加領域を生成するoutpainting用配布物。配布元の説明では、元画像を位置・サイズを保って残すことを狙い、6または8ステップ（Turbo版は8ステップ、base版は40ステップ）で実行します。

## 目的・背景

- 配布元は、一般的な画像生成・編集モデルでは拡張時に元写真が再構成されたり位置が変わったりすることがあるとして、このLoRAを元画像の保持と周辺領域の生成に特化させたと説明しています。掲載された比較値は作者による20枚の例での測定で、独立ベンチマークではありません。

## 収録ファイル

- ComfyUI向けのLoRAファイル4種（6-step、8-step、Turbo、base）と、すぐ使えるワークフロー、使用例、カスタムノードを含むと配布元が説明しています。基盤モデルおよび一部の派生LoRAは別途必要です。

## 実行条件

- ComfyUIをQwen-Image-2.1のネイティブ対応版に更新するよう配布元が案内しています。ワークフローではComfy-Org/Qwen-Image-2.1、PrunaAI/P-Q-Image-2.1-Comfy、および本リポジトリのモデルを使用します。Prompt Enhancerはワークフローで無効でもComfyUIがファイルの存在を確認すると記載されています。必要VRAMの数値は確認できませんでした。ライセンスはqwen-researchです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布元の案内では、対応するワークフローをComfyUIに読み込み、写真を用意して各辺に追加する量を設定し、必要ならシーン説明を加えて実行します。元の写真を大きなキャンバスに置き、生成部分をフラットなRGB(128,128,128)で塗り、境界をくっきりさせる入力方式です。各variantは対応する基盤モデル、ステップ数、設定と組み合わせます。

## 変更履歴

- 2026-12-24: 初回登録
