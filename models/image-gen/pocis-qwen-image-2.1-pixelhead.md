---
name: "Qwen-Image 2.1 Direct Pixel Head"
genre: "image-gen"
url: "https://huggingface.co/pocis/Qwen-Image-2.1-PixelHead"
model: "pocis/Qwen-Image-2.1-PixelHead"
license: "mit"
flags: ["unverified"]
risk_notes: "元投稿の5.55 ms・1024→2048約12 ms・67倍という数値は、確認したモデルカードのベンチマークに見当たらず、版や測定条件を確認できません。カード掲載の速度・画質値は配布者の報告であり、独立実測ではありません。"
downloads: 0
likes: 32
created: "2026-11-22"
updated: "2026-11-26"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/wildmindai/status/2124629496062181571"]
fetched_at: "2026-12-27T06:32:14.501387+00:00"
---

# Qwen-Image 2.1 Direct Pixel Head

## 出来ること

- モデルカードの説明では、Qwen-Image 2.1の生成後デコードに使うComfyUI用の直接ピクセル読出しヘッドです。標準VAEデコーダの代替として使う構成で、v0.1には1倍・2倍出力、v0.3にはHaarウェーブレット方式の1倍出力が記載されています。

## 目的・背景

- 配布者は、標準VAEより小さい重みと短いデコード時間を目標として説明しています。カード掲載の1024×1024 NVIDIA L4ベンチマークでは、v0.3 BF16を37.51 ms、公式VAEを671.57 ms、v0.1 BF16を7.77 msと報告しています。これらは配布者報告で、独立実測ではありません。

## 収録ファイル

- モデルカードにはv0.3 BF16（79.3 MiB）・FP32（158.1 MiB）、v0.1 BF16（48.8 MiB、1倍）・BF16（52.1 MiB、1倍・2倍）、v0.2 BF16（78.5 MiB）などの重みと、ComfyUIワークフローJSONが掲載されています。

## 実行条件

- ComfyUI用の配布物です。モデルカードはv0.3重みにComfyUI-QwenImage21-PixelHead v1.3.0以降が必要と案内しています。基盤モデルの利用条件は各上流モデルのライセンスに従います。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードから重みとComfyUIワークフローを選び、対応するComfyUI-QwenImage21-PixelHeadノードで読み込みます。v0.3を使う場合はノードv1.3.0以降が必要と配布者が案内しています。具体的な導入手順や環境ごとの動作は独立に確認していません。

## 変更履歴

- 2026-12-27: 初回登録
