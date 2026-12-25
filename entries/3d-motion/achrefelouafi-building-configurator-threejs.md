---
name: "VolumeCraft"
genre: "3d-motion"
url: "https://github.com/achrefelouafi/building-configurator-threejs"
repo: "achrefelouafi/building-configurator-threejs"
stars: 62
forks: 13
open_issues: 0
size_kb: 48551
language: "TypeScript"
created: "2026-11-21"
updated: "2026-11-23"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 5
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/dextune/status/2133562873053847713"]
fetched_at: "2026-12-25T02:52:11.718154+00:00"
---

# VolumeCraft

## 出来ること

- READMEによると、面を選択して矢印をドラッグし、押し出し・彫り込み・分割・インセット・セットバックを編集できる。右側のビューポートにはPBR建築表示が連動する。箱型、段状タワー、片持ち、中庭のプリセットがあり、高さ・階数・延べ床面積・露出面数の表示と50ステップの取り消し／やり直しを備える。WebGPUを使用し、WebGL2へのフォールバックも記載されている。

## 目的・背景

- 建築初期のボリューム検討向けに、CAD風の形状編集と外観の確認を並行して行う構成。READMEは石灰岩・レンガ・トラバーチンのスタイルと、Golden・Day・Twilightの照明プリセットを説明している。

## 依存関係

- README記載の構成はThree.js（WebGPU・TSL）、React 19、TypeScript 5.7、Vite 6。個別パッケージの厳密なバージョン制約は添付READMEでは確認できない。

## 実行条件

- Node.js 18以上とnpm、WebGPUまたはWebGL2対応の現行ブラウザー。READMEはChromeとEdgeを例示している。プロジェクトはMIT、同梱PBRテクスチャとHDRIはCC0 1.0 Universalと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: 同梱PBRテクスチャとHDRIはCC0 1.0 UniversalとREADMEに記載。（出典: https://github.com/achrefelouafi/building-configurator-threejs）
商用利用: READMEは同梱PBRテクスチャ・HDRIについてCC0 1.0による自由な利用・改変・再配布を記載。商用利用の個別条件は明記されていない。（出典: https://github.com/achrefelouafi/building-configurator-threejs）
クレジット表記: コード（MIT）を複製・再配布する場合、著作権表示と許諾表示の同梱が必要。作品へのクレジット掲載義務は明記なし。fetched_at=2026-12-25（出典: https://github.com/achrefelouafi/building-configurator-threejs/blob/main/LICENSE）
対応ファイル形式: ambientCGのPBRテクスチャは1K-JPGと記載。HDRIの拡張子は不明。（出典: https://github.com/achrefelouafi/building-configurator-threejs）

## 最短手順

- リポジトリをcloneし、building-configurator-threejsに移動してnpm install、npm run devを実行する。ブラウザーで開き、面をクリックして矢印をドラッグする。Eで押し出し、Sでセットバック、Kで分割、Iでインセットに切り替える。製品ビルドはnpm run build、プレビューはnpm run preview。

## 変更履歴

- 2026-12-25: 初回登録
