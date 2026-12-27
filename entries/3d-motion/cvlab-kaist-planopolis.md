---
name: "Planopolis"
genre: "3d-motion"
url: "https://github.com/cvlab-kaist/Planopolis"
repo: "cvlab-kaist/Planopolis"
license: "MIT"
stars: 18
language: "Python"
created: "2026-12-10"
updated: "2026-12-15"
forks: 2
open_issues: 1
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 278601
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・効果は作者側の説明で、独立した実機検証は未確認。コードはMITだが、モデル重みはCC BY-NC 4.0。動画用重みにはNVIDIA Open Model Licenseの条件も適用される。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Machinedelusion/status/2131956525673619473"]
fetched_at: "2026-12-27T06:08:21.209568+00:00"
---

# Planopolis

## 出来ること

- semantic mapとabsolute height mapから、各面に意味ラベルが付いた詳細な3D都市メッシュを生成する。生成メッシュから深度・意味情報をレンダリングし、カメラ軌道とテキストプロンプトを条件に都市の外観を動画化する。READMEでは生成動画を1クリップあたり5秒・16 fpsとしている。これらはREADMEに記載された機能説明で、独立検証済みの性能を示すものではない。

## 目的・背景

- 上面レイアウトに忠実な詳細形状の生成と、新規生成形状に対する意味情報の利用を目指す研究実装。READMEは、semantic mapとheight mapから意味付き都市メッシュを作り、その情報を動画生成の条件に使う構成を説明している。

## 依存関係

- READMEによると、動画生成には別途インストールするCosmos-Transfer2.5を使用し、TRELLIS.2、GenRecon、nvdiffrastも関連する。nvdiffrastは別途インストール。詳細な依存関係・導入条件はREADMEから確認できるdocs/INFERENCE.mdおよびdocs/VIDEO.mdを参照。

## 実行条件

- 入力ディレクトリにsemantic.png、height.npy（absolute height map）、canvas.jsonを用意する。READMEは解像度を1ピクセルあたり0.0977 m、マップサイズは任意とし、50 mの重複ウィンドウで処理すると説明している。推論例: `python infer.py --input MAP_DIR --output OUT`。動画は `python video.py render --scene OUT`、続いて `python video.py generate --scene OUT`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEが案内するdocs/INFERENCE.mdに従って環境を用意し、`semantic.png`、`height.npy`、`canvas.json`を含む入力ディレクトリを作成する。
2. `python infer.py --input MAP_DIR --output OUT` を実行し、都市メッシュと面ごとの意味情報を生成する。
3. `python video.py render --scene OUT` でカメラ軌道に沿った条件画像をレンダリングする。独自軌道は `--trajectory FILE` で指定可能とREADMEに記載。
4. `python video.py generate --scene OUT` で動画生成を行う。動画工程の環境条件はdocs/VIDEO.mdを参照。

## 変更履歴

- 2026-12-27: 初回登録
