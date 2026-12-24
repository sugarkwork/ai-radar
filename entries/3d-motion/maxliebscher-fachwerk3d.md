---
name: "Fachwerk3D"
genre: "3d-motion"
url: "https://github.com/maxliebscher/Fachwerk3D"
repo: "maxliebscher/Fachwerk3D"
license: "MIT"
stars: 15
language: "JavaScript"
created: "2026-12-17"
updated: "2026-12-18"
forks: 2
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 6724
archived: false
flags: ["unverified"]
risk_notes: "READMEでは生成結果をpreview専用・exportable=falseとし、GLB出力なしと明記。寸法・接合部・構造経路はモデリング上の仮定で、構造認証はない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2133842205102027081"]
fetched_at: "2026-12-24T05:53:12.308555+00:00"
---

# Fachwerk3D

## 出来ること

- 編集可能な設定から木骨造住宅のフレーム、壁面、開口部、床、屋根を生成し、シーンに配置できるThree.jsグループを作る。階数、間口、軒の張り出し、塔、出窓などを設定できる。家の計画情報、寸法、レベル、調整内容、未解決項目も取得可能。生成結果は視覚プレビュー用で、GLB出力には対応しない。

## 目的・背景

- 歴史的な木骨造建築の例をもとにしたパターンを使い、Three.jsシーン向けの住宅モデルを手続き的に組み立てる。寸法、接合部、構造経路はモデリング上の仮定であり、構造認証を提供しない。

## 依存関係

- Three.js 0.185.1とそのaddonsを使用する。仕上げにはCanvas 2Dが必要。塗装パネルにはブラウザーのdocumentが必要で、workerではOffscreenCanvasとthree.infillArt: 'plain'を使う。

## 実行条件

- ライブデモはインストール不要。プロジェクトへの導入では配布ソースからdist/fachwerk3d.jsをコピーし、Three.js 0.185.1とaddonsを使用する。ローカルデモはリポジトリルートをHTTPで配信して開く。ジェネレーターの変更・モジュール再構築にはnpm install後、リポジトリルートでnpm testを実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 配布されたfachwerk3d.jsをプロジェクトに置き、Three.jsのscene等を用意する。`import { exampleHouse, planHouse, buildHouse } from './fachwerk3d.js'`で読み込み、`exampleHouse('muehlbach')`で設計を取得。例として`design.floors[1].turret = 'left'`を設定し、`planHouse(design)`で計画を確認、`buildHouse(design, { detail: 'close' })`で生成する。戻り値の`group`を`scene.add(house.group)`で追加してレンダリングする。不要になったら`house.dispose()`を呼ぶ。

## 変更履歴

- 2026-12-24: 初回登録
