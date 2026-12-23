---
name: "Fieldwork"
genre: "3d-motion"
url: "https://github.com/lewodro/fieldwork"
repo: "lewodro/fieldwork"
license: "MIT"
stars: 16
language: "JavaScript"
created: "2026-12-18"
updated: "2026-12-23"
forks: 2
open_issues: 0
commits_30d: 42
commit_cadence: "daily"
commits_90d: 42
size_kb: 12200
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/nagi_aiwatch/status/2135579312887849372"]
fetched_at: "2026-12-23T18:31:06.482924+00:00"
---

# Fieldwork

## 出来ること

- 作者のREADMEによると、ブラウザー上でプロシージャルな地形や植生、風、水、照明などを編集し、PNG、WebM、アニメーションHTML、glTF/GLB、OBJ、PLY、地形高低マップ、Scene JSONなどを出力できます。Groveでは島の地形や植生、天候などを編集できると説明されています。

## 目的・背景

- READMEでは、描くような操作で動きのあるフィールドや島を作り、壁紙・Web背景・ゲームエンジン向けアセットとして利用するツールと説明されています。

## 依存関係

- READMEはランタイム依存関係なしと記載しています。

## 実行条件

- READMEは静的ファイルとネイティブES modulesで動作し、インストールやビルド工程は不要と説明しています。WebGL 2がない場合も一部の地形設計とアセット出力は利用できるとの記載があります。WebM録画にはブラウザーのWebM録画対応が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Studioを開き、プリセットを選ぶかShuffleを使います。Flora、Wind、Density、Height、Hills、Roughness、Sun height、Water、Waterfall、Lightなどのコントロールで調整し、フィールド上をドラッグして茎を曲げます。表示を整えたら出力します。ゲーム向けの手順として、Quiet pondを選び、ExportでLightまたはDenseを選んでGLBを出力し、頂点カラーを有効にしたマテリアルで読み込む方法がREADMEに記載されています。静的メッシュでは風が止まり、アニメーションglTFはモーフターゲットを使い、フィールドを最大1,500本の草に制限すると説明されています。

## 変更履歴

- 2026-12-23: 初回登録
