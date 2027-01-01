---
name: "Blenderで人物を転倒させる RagdollGen"
genre: "3d-motion"
url: "https://vfx-desk.com/articles/ragdollgen"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "記事掲載の説明に基づく手順で、アドオンの実機動作や再現性は独立確認していない。Blender 5.3対応、価格、ライセンス等は配布元の商品ページの記載。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/VFXDESK/status/2138678576073621762"]
fetched_at: "2027-01-01T08:18:52.077531+00:00"
---

# Blenderで人物を転倒させる RagdollGen

## テーマ

- BlenderアドオンRagdollGenを使い、キャラクターの既存アニメーションから物理による転倒へ移行し、這い・立ち上がりを経て編集可能なActionへベイクする手順を紹介する記事。

## 著者の主張

- 記事は、Start Frameで転倒開始を指定し、0にすると衝突まで待機できると説明。HitやExplosionで衝撃を設定し、這う行き先・開始までの間・速さ、立ち上がりまでの時間や元の動きへの復帰を調整できるとしている。導入例では、人物メッシュへRagdollGen、床へColliderを配置し、Use Ragdollを有効にしてStart Frameを30に設定、AnimationからBake Animationを実行する。手修正したキーを残すには先にActionを複製し、設定変更後はRecalculate、元に戻す場合はDelete Bakeを使うとの説明。血しぶき・壁への飛散・這い跡は流体ベイクなしで追加でき、血だけならTear Offを無効にするとしている。

## 裏取り・注意点

- 対象記事には公開日2026-12-22が表示されている。配布元Superhiveの商品ページでは、RagdollGen 1.14.7、Blender 5.3でテスト、価格$29、GPL、CyclesとEeveeの記載を確認した。配布元は利用者自身のリグ付きキャラクターとアニメーションが必要と説明している。これらは配布元の記載であり、独立した動作実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://vfx-desk.com/articles/ragdollgen
配布元の商品ページ: https://superhivemarket.com/products/ragdollgen?num=1&src=new

## 変更履歴

- 2027-01-01: 初回登録
