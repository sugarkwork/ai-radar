---
name: "MiniMax-H3-Facial-Realism-CloseUp"
genre: "video-gen"
url: "https://huggingface.co/prithivMLmods/MiniMax-H3-Facial-Realism-CloseUp"
model: "prithivMLmods/MiniMax-H3-Facial-Realism-CloseUp"
license: "other"
flags: ["unverified"]
risk_notes: "配布者はLoRAを実験的とし、生成結果にアーティファクトが生じる可能性を記載。投稿者の照明・肌質の効果報告は独立検証されていない。ライセンスはMiniMax H3 Community Licenseに従うとされるが、利用条件の詳細はこの確認では特定していない。"
downloads: 24610
likes: 100
created: "2026-08-31"
updated: "2026-08-31"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/mapte_fireball/status/2133825436119687324"]
fetched_at: "2026-12-24T08:33:06Z"
---

# MiniMax-H3-Facial-Realism-CloseUp

## 出来ること

- MiniMax H3向けの顔表現LoRA／Adapter。モデルカードは、顔のディテールや微細な表情を扱う実験的なアダプターと説明している。投稿者は、アップスケール後の黒い斑点や粗い毛穴を抑える目的で使用したと報告しているが、この効果は独立検証されていない。

## 目的・背景

- 投稿者は、頬の強い反射を抑える照明指定とLoRAを併用した生成例を共有。1キャラクター・2シードでの検証と記し、肌がのっぺりする場合があるという意見にも触れている。

## 収録ファイル

- チェックポイントは配布元のモデルカードから確認できる。投稿者は1800または2000を推奨し、モデルカードも同じチェックポイントを推奨している。

## 実行条件

- ベースモデルはMiniMax H3。モデルカード上の仕様はRank 16、トリガー語 `Facial Realism`、学習ステップ数2000、既定解像度480×832。カードでは実験的なLoRAでアーティファクトが生じる可能性を明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 投稿者の設定例：強度1.0、トリガー `Facial Realism:`、チェックポイント1800または2000、Rank 16。照明プロンプト例：`broad, diffused, low-contrast light from a large soft source near the camera`、`soft, matte, evenly powdered skin`。投稿者による設定・効果報告であり、公式資料の手順や独立した性能確認とは区別する。

## 変更履歴

- 2026-12-24: 初回登録
