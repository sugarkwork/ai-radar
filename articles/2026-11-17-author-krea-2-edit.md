---
name: "Krea 2 Editの連続編集で起きるピクセルドリフト対策"
genre: "article"
url: "https://www.reddit.com/r/StableDiffusion/comments/1xx4lvj/seems_like_i_solved_krea_2_edit_pixel_drift/"
published: "2026-11-17"
flags: ["unverified"]
risk_notes: "ドリフト低減の数値と効果は投稿者の報告であり、独立実測ではない。実用上の再現性は未確認。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2122616677368017045"]
fetched_at: "2026-12-22T19:21:09.936449+00:00"
---

# Krea 2 Editの連続編集で起きるピクセルドリフト対策

## テーマ

- ComfyUIでKrea 2 Editを連続使用した際、未編集部分に生じるというピクセルドリフトへの対策。

## 著者の主張

- 投稿者は、元のcomfyui-krea2editのforkにsource holdを追加し、編集中に画像を元画像へ引き戻す仕組みと、編集範囲外を保護する任意マスクを実装したと説明している。元ノードと自作forkを同一画像・同一seedで6回編集した比較として、平均ピクセルドリフトを元ノード0.076、fork（マスクなし）0.0017、fork（マスクあり）0.0008と報告している。導入方法やサンプルworkflowは投稿内で案内されるforkのリポジトリを参照。

## 裏取り・注意点

- これらの比較値とドリフト抑制効果は投稿者の主張で、独立検証結果ではない。投稿本文は手順の概要を示すが、再現に必要な詳細はリンク先リポジトリのexample workflowに案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [投稿本文](https://www.reddit.com/r/StableDiffusion/comments/1xx4lvj/seems_like_i_solved_krea_2_edit_pixel_drift/)。投稿者が案内する[comfyui-krea2edit-advanced README](https://github.com/FurrySphere/comfyui-krea2edit-advanced)にはforkの変更点と使い方の説明がある。

## 変更履歴

- 2026-12-22: 初回登録
