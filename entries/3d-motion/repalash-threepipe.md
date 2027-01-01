---
name: "threepipe"
genre: "3d-motion"
url: "https://github.com/repalash/threepipe"
repo: "repalash/threepipe"
license: "Apache-2.0"
stars: 987
language: "TypeScript"
created: "2023-05-25"
updated: "2027-01-01"
forks: 76
open_issues: 95
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 167296
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2126209413543272741"]
fetched_at: "2027-01-01T03:52:52.322014+00:00"
---

# threepipe

## 出来ること

- three.jsを基盤に、モデルビューアー、コンフィギュレーター、編集機能などをWebアプリに組み込める。プラグインでレンダリング効果、操作、ファイル形式、設定パネルを追加し、オブジェクト・マテリアル・カメラ・設定のアニメーション、undo、シーンとプラグイン設定の保存に対応するとREADMEは説明している。GLBへの設定保存と再読み込み例も掲載されている。

## 目的・背景

- READMEは、ブラウザーで3Dを探し、作り、共有し、サイト・アプリ・ゲームに組み込むためのオープンソース基盤と説明している。

## 依存関係

- README記載の基盤はthree.js。プラグインは必要に応じて追加する構成で、例では`@threepipe/plugin-tweakpane`を使用する。

## 実行条件

- READMEのクイックスタートはNode.jsのnpmによるプロジェクト作成、またはブラウザーでHTMLとES modulesを使う方法を示す。React、Next.js、Vue、Svelte向けのガイドも案内されている。細かな対応環境や要件はREADME抜粋では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 新規プロジェクトは`npm create threepipe@latest`で開始できる。単一HTMLの例では`threepipe`の`ThreeViewer`を読み込み、canvasを渡してビューアーを作成し、環境マップとGLBを読み込む。プラグイン例では`npm install threepipe @threepipe/plugin-tweakpane`の後にSSAOと設定UIを登録し、`viewer.exportScene()`でシーンをGLBとして書き出す。

## 変更履歴

- 2027-01-01: 初回登録
