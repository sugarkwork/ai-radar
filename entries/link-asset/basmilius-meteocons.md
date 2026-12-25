---
name: "Meteocons"
genre: "link-asset"
url: "https://github.com/basmilius/meteocons"
repo: "basmilius/meteocons"
stars: 1719
forks: 176
open_issues: 10
size_kb: 171250
language: "TypeScript"
created: "2019-02-19"
updated: "2026-04-12"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/awe0_io/status/2135983423227658336"]
fetched_at: "2026-12-24T17:36:42.773224+00:00"
---

# Meteocons

## 出来ること

- 天気アイコン475点以上を4スタイル（Fill、Flat、Line、Monochrome）で提供。アニメーションSVG、静的SVG、Lottie JSONの各パッケージがある。

## 目的・背景

- READMEでは、現代的なWeb向けの手作りアニメーション天気アイコン集として説明されている。

## 依存関係

- Lottie形式を利用する例では `lottie-web` を読み込む。READMEに示されたパッケージ導入コマンドはBunの `bun add`。

## 実行条件

- READMEの開発環境要件はBun 1.0以上とFigma Personal Access Token。トークンには `file_content:read` スコープを指定する手順が記載されている。これはエクスポートパイプラインの開発条件であり、配布済みアイコンの利用条件とは区別する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: Meteoconsの天気アイコンはMIT。（確認日: 2026-12-25、出典: https://github.com/basmilius/meteocons）
商用利用: MITの対象部分は商用利用・改変・再配布可。（確認日: 2026-12-25、出典: https://github.com/basmilius/meteocons）
クレジット表記: 複製または重要部分に著作権表示と許諾文を含める。画面上の作者名表示とは別。（確認日: 2026-12-25、出典: https://github.com/basmilius/meteocons）
対応ファイル形式: アニメーションSVG、静的SVG、Lottie。（確認日: 2026-12-25、出典: https://github.com/basmilius/meteocons）

## 最短手順

- SVGを使う場合は `bun add @meteocons/svg` を実行し、README例のようにSVGファイルを `<img>` の `src` に指定する。Lottieを使う場合は `bun add @meteocons/lottie` と `lottie-web` を用意し、JSONアニメーションを `lottie.loadAnimation` に渡す。静止SVGは `@meteocons/svg-static`。

## 変更履歴

- 2026-12-24: 初回登録
