---
name: "CCP6/DopeRef"
genre: "video-gen"
url: "https://huggingface.co/CCP6/DopeRef"
model: "CCP6/DopeRef"
license: "other"
downloads: 59364
likes: 76
created: "2026-12-10"
updated: "2026-12-12"
flags: ["unverified"]
risk_notes: "ライセンス欄は「other」で、READMEは元のMiniMax H3ライセンスと利用規約に従うよう案内しているが、この配布ページだけでは適用条件の詳細を確定できない。画質改善の説明は配布者の記述および掲載比較に基づき、独立検証ではない。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Machinedelusion/status/2132643552652107950"]
fetched_at: "2026-12-26T12:00:30Z"
---

# CCP6/DopeRef

## 出来ること

- MiniMax H3のFL2VAとRef2VAを組み合わせたハイブリッドモデル。配布者は、FL2VA由来の動きの保全とRef2VA由来の参照追従を狙い、高速動作時のゴースト／折り目状アーティファクトを減らす設計と説明している。

## 目的・背景

- 配布者の説明では、Ref2VAの高速動作時に見られるゴーストや「cellophane」状のアーティファクトを抑え、`<Picture>`／`<Video>`参照追従を保つことが目的。READMEには同一seed・設定での比較動画と静止画が掲載されているが、効果の一般性は独立には確認していない。

## 収録ファイル

- READMEの記載では、3.95 GBおよび6.31 GBのComfyUI用diff LoRA、20.97 GBのint8_convrot単体UNET、40.23 GBのbf16単体UNET、マージレシピJSONを収録。

## 実行条件

- README記載のLoRA利用には、Comfy-Orgのpruned FL2VAベース（int8_convrotまたはbf16）が必要。LoRAはComfyUI標準の`LoraLoaderModelOnly`でstrength 1.0として読み込む。単体UNET版は`UNETLoader`で読み込む。LoRAは66 GBのunpruned FL2VAベースには対応しないとの記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- LoRA版は対応するpruned FL2VAを`UNETLoader`で読み込み、DopeRef LoRAを`LoraLoaderModelOnly`でstrength_model 1.0として適用する。配布者はカスタムノード不要と説明。単体UNET版は`UNETLoader`で直接読み込む。

## 変更履歴

- 2026-12-26: 初回登録
