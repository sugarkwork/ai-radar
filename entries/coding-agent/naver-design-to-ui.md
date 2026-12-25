---
name: "Design-To-UI"
genre: "coding-agent"
url: "https://github.com/naver/design-to-ui"
repo: "naver/design-to-ui"
license: "Apache-2.0"
stars: 111
language: "Python"
created: "2026-08-03"
updated: "2026-08-11"
forks: 10
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 241
archived: false
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/tangtang_babe/status/2123751209374785810"]
fetched_at: "2026-12-25T22:17:56.636936+00:00"
---

# Design-To-UI

## 出来ること

- READMEによると、FigmaデザインをAndroid Compose/XMLおよびiOS SwiftUI/UIKitのネイティブUIへ変換するClaude Codeプラグイン。7-Stepパイプラインで、共通手順とプラットフォーム別のアセット処理・コード変換を組み合わせる。design-qaによる画面比較・調整、Figma変更の反映、デザイナーから開発者へのハンドオフ用コマンドも含む。

## 目的・背景

- FigmaをもとにネイティブUIを作成し、デザイン確認と反復修正を進めるためのワークフローを提供する。READMEは、プロジェクト固有のデザイントークンや共通コンポーネントを`.claude/skills/project-design-system/SKILL.md`に設定するよう案内している。

## 依存関係

- README記載の利用環境はClaude CodeとFigma。エセット処理ではFigma REST API用のPersonal Access Tokenが必要とされ、SVGからVector Drawable XMLへの変換には`vd-tool`、PNGからWebPへの変換にはmacOS向け`webp`、Android用には`JAVA_HOME`の設定が案内されている。変換ツールの導入はREADMEで選択項目とされている。

## 実行条件

- READMEにはClaude Codeへのマーケットプレイス追加・プラグイン導入と、導入後のClaude Code再起動手順がある。対応対象としてAndroid Compose/XML、iOS SwiftUI/UIKitを記載。Android Studio、Xcode、エミュレーター等を含む検証環境の準備はREADMEの利用フローで説明されるが、各OS・バージョンの対応範囲は提示されたREADME本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeで`/plugin marketplace add https://github.com/naver/design-to-ui.git`を実行してマーケットプレイスを追加し、`design-to-ui`プラグインをインストールする。再起動後、Figma URLをClaude Codeに渡して変換を依頼する。READMEはプロジェクトごとの`project-design-system`設定も必要としている。

## 変更履歴

- 2026-12-25: 初回登録
