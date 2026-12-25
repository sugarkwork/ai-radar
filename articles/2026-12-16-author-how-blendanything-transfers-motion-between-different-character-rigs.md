---
name: "How BlendAnything Transfers Motion Between Different Character Rigs"
genre: "3d-motion"
url: "https://80.lv/articles/how-blendanything-transfers-motion-between-different-character-rigs"
published: "2026-12-16"
flags: ["unverified"]
risk_notes: "動作や品質に関する記述は記事の著者である研究者の報告で、独立した実機検証ではありません。実用・再現性は未確認です。著者も大きく異なる骨格間では接地やジッターに課題があると述べています。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/80Level/status/2133285719032365403"]
fetched_at: "2026-12-25T18:33:49.789938+00:00"
---

# How BlendAnything Transfers Motion Between Different Character Rigs

## テーマ

- BlendAnythingの拡散モデルを使い、異なる骨格構造のキャラクター間でアニメーションをブレンド・リターゲットする仕組みと、BlenderのNLA Editorでの操作を研究者が解説する。

## 著者の主張

- 著者らによると、方式はモーションを骨格に依存しない潜在表現へ変換するMotion Diffusion Autoencoderで、意味エンコーダーと確率的デコーダーから構成される。関節位置・回転、速度、接地情報などを入力に使い、対象骨格の構造を条件として動きを再構成する。2つのアニメーションストリップを選び、重なりの長さとBlenderのinfluenceカーブ、出力先の骨格を指定してブレンドできる。単一ストリップを別骨格へ移すリターゲットも同様の手順で行い、生成結果はBlenderに戻して編集できるという。

## 裏取り・注意点

- 記事はBlendAnythingの研究者による解説で、方式・操作・実験結果は著者らの説明として掲載。研究者らはTruebones Zooの73キャラクター、1,500未満のアニメーションを用いたこと、骨格差が大きい場合の接地やジッターの課題を述べている。公式GitHub READMEでもNLAからのブレンド／リターゲットとBlenderクライアント・推論サーバー構成を確認できる。実用・再現性は独立には確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事（2026-12-16公開）: https://80.lv/articles/how-blendanything-transfers-motion-between-different-character-rigs
公式GitHub README: https://github.com/mmlab-cv/BlendAnything

## 変更履歴

- 2026-12-25: 初回登録
