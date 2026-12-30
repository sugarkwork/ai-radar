---
name: "Sketch2Scene: Automatic Generation of Interactive 3D Game Scenes from User's Casual Sketches"
genre: "article"
url: "https://xrvisionlabs.github.io/Sketch2Scene/"
published: "2024-08-08"
flags: ["unverified"]
risk_notes: "手順と効果は著者らのプロジェクトページ上の説明。実用性・再現性は独立に確認していない。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/cutetoxicguy/status/2137987019456561419"]
fetched_at: "2026-12-30T20:40:19.615033+00:00"
---

# Sketch2Scene: Automatic Generation of Interactive 3D Game Scenes from User's Casual Sketches

## テーマ

- 手描きスケッチとテキスト記述を入力に、等角投影の参照画像を介してインタラクティブな3Dゲームシーンを生成するSketch2Sceneの研究プロジェクトページ。

## 著者の主張

- 著者らの説明では、処理は等角2D画像生成、視覚的シーン理解、手続き型3Dシーン生成の3段階。ControlNetでスケッチとテキストから等角参照画像を作り、Grounded Segment Anythingなどで前景オブジェクトを分離する。ベースマップをinpaintingで補完した後、Depth-AnythingとPoisson再構成で粗い地形メッシュを作り、SAMとOspreyを用いてheightmapとtexture splatmapを得る。建物などはインスタンス分割で参照画像と配置姿勢を推定し、検索または再構成に使う。最終シーンはUnityで構成すると説明している。著者らは、生成シーンを歩き回れるゲーム環境として提示している。

## 裏取り・注意点

- 公式プロジェクトページに処理構成と使用手法の記載がある。これは著者らによる説明であり、独立した実機検証ではない。ページには再現用コードや実行環境の詳細な手順は示されていないため、実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Sketch2Scene公式プロジェクトページ。論文リンクも同ページに掲載。

## 変更履歴

- 2026-12-30: 初回登録
