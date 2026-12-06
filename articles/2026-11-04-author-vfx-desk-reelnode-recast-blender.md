---
name: "VFX DESK: ReelNode Recast — 演者差し替え・合成とカメラのBlender再構成"
genre: "article"
url: "https://vfx-desk.com/articles/reelnode-recast"
published: "2026-11-04"
flags: []
type: "article"
added: "2026-12-06"
first_seen: "2026-12-06"
risk_notes: ""
sources: ["https://x.com/VFXDESK/status/2119984102011228290"]
fetched_at: "2026-12-06T05:41:57.352785+00:00"
---

# VFX DESK: ReelNode Recast — 演者差し替え・合成とカメラのBlender再構成

## テーマ

- VFX DESKの記事が紹介する、ReelNode RecastというComfyUIノードとワークフロー集。演者をキャラクター画像をもとに差し替えてプレートへ合成する工程と、参照映像のカメラ動きを読みBlenderシーンに組み直す工程を扱う。

## 著者の主張

- 記事は、ComfyUIのRecastパネルに映像とプレートを入れ、床の線・高さ・色合わせを設定して「Recast onto plate」を実行する手順を紹介している。マットはAlpha Genで生成するか既存のものを使い、「Open as workflow」でノードグラフとして開けるとしている。導入手順はcustom_nodesへリポジトリをcloneし、requirements.txtをpipでインストールすること。必要なモデル重みは同梱されず、LTX-2.5のモデル・VAE・Alpha Gen IC-LoRA等と、演者差し替え用のMiniMax H3 ref2v turboおよびキャラクター差し替えLoRAが挙げられている。記事によれば、ComfyUIのLTX・H3ノードとComfyUI-LTXVideoも必要。これらは記事およびREADMEに記載された手順・要件であり、ここでは実機での動作確認を示すものではない。

## 裏取り・注意点

- 公式リポジトリREADMEを確認し、パネルで映像とプレートを指定する操作、マット選択、custom_nodesへの導入、依存するモデル類とComfyUI-LTXVideoの記載を照合した。READMEは、カメラ読み取り結果のラベルは目安で、速い動きでは被写体の動きを手ぶれと誤読する場合があると説明する。またAlpha Genは1回121フレームまでで、長い映像は105フレームずつずらし、16フレームの重なりをクロスフェードする手順を記載。Blender用カメラ経路は実寸ではなく、被写体のフレーミングに合わせたものとしている。記事とREADMEの説明を掲載しており、ノード・ワークフローの実用性や再現性は未確認。記事によると16GB GPUでの処理時間はREADME記載値。モデル重みは別途入手し、それぞれのライセンス条件に従う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事（公開日・操作手順・要件・注意点）: https://vfx-desk.com/articles/reelnode-recast
公式リポジトリREADME（機能・導入・依存関係・制限の照合）: https://github.com/sonicule/reelnode-recast

## 変更履歴

- 2026-12-06: 初回登録
