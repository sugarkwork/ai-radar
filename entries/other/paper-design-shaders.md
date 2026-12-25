---
name: "Paper Shaders"
genre: "other"
url: "https://github.com/paper-design/shaders"
flags: ["unverified"]
risk_notes: "性能とブラウザー・端末対応の範囲はREADMEで目標として示されており、具体的な測定結果や対応バージョンは記載されていない。0.0.xでも破壊的変更があり得る。"
repo: "paper-design/shaders"
stars: 4281
forks: 206
open_issues: 17
size_kb: 224279
language: "TypeScript"
created: "2024-10-09"
updated: "2026-12-18"
archived: false
license: "Apache-2.0"
commits_30d: 6
commits_90d: 14
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/RealMarvelX/status/2136040328511553695"]
fetched_at: "2026-12-25T01:14:58.643684+00:00"
---

# Paper Shaders

## 出来ること

- Webサイトの背景に質感を加えたり、形状や文字でマスクしたりするHTML canvasシェーダーを提供する。アニメーションの有無を選択でき、Reactの例ではMeshGradientとDotOrbitの色や設定を変更できる。

## 目的・背景

- READMEでは、デザイナーがシェーダーを視覚的に扱い、軽量なコードとして書き出せることを目標としている。

## 依存関係

- READMEはHTML canvasシェーダーを依存関係ゼロと説明している。Vanilla JS向けは@paper-design/shaders、React向けは@paper-design/shaders-reactを使用する。

## 実行条件

- Vanilla JSとReact JSをサポート対象として記載。Vueなどは将来のコミュニティPRを受け入れる意向が示されている。ブラウザーや端末の具体的な対応バージョンは不明。依存パッケージのバージョン固定が推奨されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Reactでは npm i @paper-design/shaders-react、Vanilla JSでは npm i @paper-design/shaders を実行する。ReactではMeshGradientまたはDotOrbitをインポートし、colorsやstyleなどを指定して表示する。

## 変更履歴

- 2026-12-25: 初回登録
