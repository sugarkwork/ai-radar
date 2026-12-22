---
name: "Unity Focus Texture"
genre: "other"
url: "https://github.com/yqsas/unity-focus-texture"
flags: ["unverified"]
risk_notes: "実用・再現性は独立検証していない。比較値は作者の報告。総GPUメモリ、配布サイズ、フレーム時間への効果はビルドと端末に依存する。"
repo: "yqsas/unity-focus-texture"
stars: 7
forks: 1
open_issues: 0
size_kb: 6858
language: "C#"
created: "2026-12-17"
updated: "2026-12-18"
archived: false
license: "MIT"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2134564460324938159"]
fetched_at: "2026-12-21T06:56:31.260359+00:00"
---

# Unity Focus Texture

## 出来ること

- 2D背景の指定矩形を元のサンプリング密度で保持し、周辺の密度を段階的に下げる。生成したSpriteのメッシュとUVで元の縦横比を復元する。実行時スクリプトやカスタムシェーダーは不要とREADMEに記載。

## 目的・背景

- 焦点が明確な背景や肖像画のテクスチャ容量を削減する。作者のWatermill比較ではASTC 6×6のベースレベルが684 KiBから337.5 KiBに減少（50.7%）。メッシュ、割り当てオーバーヘッド、ミップマップは計算対象外。文字、細線、繰り返し模様、透明な境界は比較時に注意する。

## 依存関係

- READMEによるとEditorアセンブリにサードパーティ依存はない。Git URLからの導入にはUnity Package Managerを使用する。ライセンスはMIT。

## 実行条件

- Unity 2022.3以降。入力はAssets内の単独のsRGB PNGまたはJPEG。Sprite Sheet、Atlas再配置、Slicing、TilingはUV対応を壊す場合がある。ASTCプレビューにはEditorでのエンコードとCPU読み戻しが必要。対象端末の形式対応とプラットフォーム設定を確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Window → Package Manager → Add package from git URL… に https://github.com/yqsas/unity-focus-texture.git を指定する。
2. Tools → Focus Texture を開き、Assetsから画像を投入する。
3. Protectedの矩形を移動・変更し、Generate comparison → Splitで比較する。
4. 周辺がぼけすぎる場合はMin density、境界の変化が急ならTransitionを増やして再生成する。
5. Export Spriteを選ぶ。SpriteRendererには *_Warp.asset を指定し、Draw ModeをSimpleにする。UGUI ImageではSimpleとUse Sprite Meshを設定する。

## 変更履歴

- 2026-12-22: 初回登録
