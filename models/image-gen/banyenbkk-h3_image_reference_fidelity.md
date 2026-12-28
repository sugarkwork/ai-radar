---
name: "H3 Image — Reference Fidelity"
genre: "image-gen"
url: "https://huggingface.co/banyenbkk/H3_Image_Reference_Fidelity"
model: "banyenbkk/H3_Image_Reference_Fidelity"
license: "other"
downloads: 0
likes: 51
created: "2026-12-05"
updated: "2026-12-05"
flags: ["unverified"]
risk_notes: "効果の説明は作者による定性的なA/B評価で、正式なベンチマークや独立した再現確認はない。参照忠実度は保証されず、他LoRAとの互換性も保証されない。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/SlipperyGem/status/2130714351162249589"]
fetched_at: "2026-12-28T10:19:32.187647+00:00"
---

# H3 Image — Reference Fidelity

## 出来ること

- MiniMax H3 Image向けの画像編集LoRA。作者は、参照画像の顔立ち、表情、服装、色などを保ちながら、指示した姿勢・向き・構図・環境の変更を行う用途として説明している。人物写真だけで学習した一方、イラスト参照や物体のターンアラウンドにも利用できると作者は述べている。参照忠実度は保証されず、未知の角度では情報が推定される。

## 目的・背景

- 作者によると、MiniMax H3 Imageで参照画像を編集する際、依頼していない顔の特徴、体格、表情、服装、アクセサリー、色が変わることがあり、それらの保持と自然な姿勢・環境変更を両立させる目的で作成した。学習データは成人50人の写真150枚から作った292組の編集ペア。効果の説明は作者による定性的なA/B評価で、正式なベンチマークではない。

## 収録ファイル

- E06、E08、E10、E12、E14、E16の各チェックポイントとFull版のsafetensorsを配布。各ファイルは約149 MB、rank 16・alpha 16。作者はE10を推奨している。

## 実行条件

- ベースモデルはMiniMax H3 Image。作者はComfyUIの標準LoRA loaderで読み込む方法を案内し、開始強度1.0、トリガーワードなしを推奨している。利用条件はMiniMax H3 Image Community License Agreementに従う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ComfyUIでMiniMax H3 Imageを使う画像編集ワークフローにLoRAを読み込み、作者推奨のE10と強度1.0から試す。保持したい特徴と変更したい内容を肯定文で指示する。作者は、詳細なネガティブ指示が意図しない概念を生成に持ち込む場合があると注意している。

## 変更履歴

- 2026-12-28: 初回登録
