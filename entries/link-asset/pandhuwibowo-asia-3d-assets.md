---
name: "Asia 3D Assets"
genre: "link-asset"
url: "https://github.com/PandhuWibowo/asia-3d-assets"
repo: "PandhuWibowo/asia-3d-assets"
license: "CC-BY-4.0"
stars: 80
language: "Python"
created: "2026-12-25"
updated: "2026-12-27"
forks: 10
open_issues: 0
commits_30d: 57
commit_cadence: "daily"
commits_90d: 57
size_kb: 1240095
archived: false
flags: ["unverified"]
risk_notes: "READMEの添付部分は末尾が途中で切れているため、追加の利用条件や形式の記載は確認できない。CC-BY-4.0はリポジトリAPIの表示であり、個別素材に適用される条件や帰属表示の詳細は添付READMEの範囲では確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2137141445597577623"]
fetched_at: "2026-12-27T13:13:12.341674+00:00"
---

# Asia 3D Assets

## 出来ること

- インドネシアの日常風景に登場する建物、乗り物、人物、商品などの3Dモデルをカテゴリ別に掲載。READMEは172点と記載し、モデルの寸法・三角形数・ダウンロードをギャラリーで案内している。GLBのbecakをWebページに表示するHTML例と、Godotで読み込むGDScript例を掲載。

## 目的・背景

- アジアの日常生活を表すゲーム向けモデル素材集として、インドネシアから展開。READMEでは実寸で、商用制作に利用可能と説明している。

## 依存関係

- Web表示例はGoogle model-viewerをjsDelivrから読み込む。Godot例はGLBをNode3Dとしてinstantiateする。必要なGodot版やその他の依存関係は添付READMEでは確認できない。

## 実行条件

- READMEのWeb例はHTMLファイルとして保存して開く手順。リポジトリ全体は1 GB超とされ、Git sparse-checkoutで選択フォルダだけ取得する例がある。Godotではassetsフォルダをプロジェクトにコピーしてモデルを読み込む。動作確認環境や対応バージョンは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: リポジトリ内の3Dアセット（スクリプトではなく素材）は Creative Commons Attribution 4.0 International（CC BY 4.0）。素材を利用・共有する条件は同ライセンスに従う。READMEは「free for commercial work」と記載。（出典: https://github.com/PandhuWibowo/asia-3d-assets/wiki/Use-an-asset）
商用利用: 3Dアセットは商用作品に利用可能。素材そのものを共有・再配布する場合はCC BY 4.0の条件が適用され、作者等の表示、ライセンスへのリンク、改変した場合の表示などが必要。商用作品の利用許可と素材単体の再配布条件を区別する。（出典: https://github.com/PandhuWibowo/asia-3d-assets）
クレジット表記: 素材を共有する場合は表示が必要。配布元Wikiは「CC BY 4.0 asks you to name the project」と案内し、各アセットのギャラリーにクレジット文をコピーするボタンがあると記載。表示文の正確な書式は対象アセットごとにギャラリーで確認。ライセンス文書の同梱要否とは別の条件。（出典: https://github.com/PandhuWibowo/asia-3d-assets/wiki/Use-an-asset）
対応ファイル形式: 配布素材はGLB形式（.glb）。一部アセットにはBlenderファイル（.blend）もあると配布元が明記。Blenderファイルは全素材に含まれるとは限らない。（出典: https://github.com/PandhuWibowo/asia-3d-assets/wiki/Use-an-asset）

## 最短手順

- Gitで取得する場合は `git clone --depth 1 --filter=blob:none --sparse https://github.com/PandhuWibowo/asia-3d-assets.git` の後、`git sparse-checkout set assets/vehicles/becak assets/buildings/joglo` を実行する。Godotではassetsフォルダをプロジェクトへコピーし、READMEの例のように `load("res://assets/vehicles/becak/becak.glb").instantiate()` で読み込む。

## 変更履歴

- 2026-12-27: 初回登録
