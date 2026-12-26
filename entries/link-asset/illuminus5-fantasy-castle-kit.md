---
name: "fantasy-castle-kit"
genre: "link-asset"
url: "https://github.com/illuminus5/fantasy-castle-kit"
repo: "illuminus5/fantasy-castle-kit"
license: "MIT"
stars: 5
language: "Python"
created: "2026-11-22"
updated: "2026-11-22"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 1674
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2136809259132469425"]
fetched_at: "2026-12-26T22:34:27.815634+00:00"
---

# fantasy-castle-kit

## 出来ること

- 城の壁、塔、建物、地面、プロップのモジュラー素材をGLBで出力し、ソケット情報を含むJSONカタログとJSON色テーマを提供する。ピースは2 m立方グリッドに合わせて配置でき、隣接条件に合うオプションメッシュを基礎メッシュに加える設計。READMEでは、手配置とwave function collapseによる村生成に使えると説明している。

## 目的・背景

- XREAL AURA向けの手追跡式城づくりサンドボックス用に制作。READMEによると、そのUnityプロジェクト自体はこのリポジトリに含まれない。

## 依存関係

- README記載のビルド依存はBlender 5.2。

## 実行条件

- Windowsではbuild.bat、または blender -b --python blender/make.py を実行して export/*.glb と export/catalog.json を生成する。BLENDER環境変数で既定以外のblender.exeを指定可能。sync.batでexport/をゲームプロジェクトへコピーできる。themes.jsonは手動編集し、ビルドでは再生成されない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: 配布素材（export/内のGLBメッシュ、catalog.json、themes.json、およびdocs/内の画像）のライセンスはCC0 1.0 Universal。コードは別途MIT License。確認日: 2026-12-27。（出典: https://github.com/illuminus5/fantasy-castle-kit/blob/main/LICENSE-ASSETS）
商用利用: 対象素材は商用利用可。完成作品への利用および素材自体の複製・改変・配布について、許可申請やクレジットは不要と記載。確認日: 2026-12-27。（出典: https://github.com/illuminus5/fantasy-castle-kit/blob/main/LICENSE-ASSETS）
クレジット表記: 対象素材の利用にクレジット表記は不要。素材の許諾文を作品に同梱する必要があるとの記載も確認できず。確認日: 2026-12-27。（出典: https://github.com/illuminus5/fantasy-castle-kit/blob/main/LICENSE-ASSETS）
対応ファイル形式: export/にはGLBメッシュ、ソケットを記述するJSONカタログ、JSON色テーマが含まれる。ビルドにはBlender 5.2が必要。（出典: https://github.com/illuminus5/fantasy-castle-kit）

## 最短手順

- Blender 5.2を用意し、リポジトリのルートで build.bat または blender -b --python blender/make.py を実行。生成物は export/ に出力される。

## 変更履歴

- 2026-12-26: 初回登録
