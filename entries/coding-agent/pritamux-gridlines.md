---
name: "gridlines"
genre: "coding-agent"
url: "https://github.com/pritamux/gridlines"
repo: "pritamux/gridlines"
license: "MIT"
stars: 293
language: "JavaScript"
created: "2026-11-21"
updated: "2026-11-22"
forks: 10
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 1969
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2124465468299677851"]
fetched_at: "2026-12-27T02:15:26.151234+00:00"
---

# gridlines

## 出来ること

- ページ上のテキスト、アイコン、コントロールの端を測定してガイド線を描き、サイドバー、ツールバー、パネル、メニュー、テーブルなどで線から外れた項目を一覧化する。監査スクリプトはヘッドレスChromiumでページを読み込み、ガイド付きの2倍解像度キャプチャとJSONレポートを保存する。READMEでは、検出結果をもとに余白を修正する整列パス向けのAgent Skillとして説明されている。

## 目的・背景

- READMEによると、インターフェース内の要素の端を少数の基準線に揃えるための整列確認を支援する。ルールの出典として、Karri SaarinenによるLinearサイドバーの再設計と、余白・端・中央揃えに関する記述、およびApple Human Interface Guidelinesのレイアウト章を挙げている。

## 依存関係

- 監査スクリプトの実行にはPlaywrightとChromiumが必要。READMEではPlaywrightを別の場所にインストールして、その場所をPW_DIRで指定する方法を案内している。

## 実行条件

- README記載の監査手順はNode.js、Playwright、Chromiumを使い、対象ページのURL、対象セレクター、幅を引数に渡す。サンプルではローカルのexamples/sidebar.htmlを対象にする。スクリプトを使わない場合はprobe.jsをページのコンソールに貼り付け、window.__gridlines()を呼び出せる。READMEはOS別条件を記載していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills add pritamux/gridlines`で追加するか、`skills/gridlines/`をエージェントのskillsフォルダーへコピーする。
2. エージェントに整列パスを依頼するか、`/gridlines line up the settings sidebar`のように呼び出す。
3. 監査スクリプトを使う場合はPlaywrightとChromiumを用意し、`PW_DIR=/tmp/gridlines-pw node skills/gridlines/audit.mjs "file://$PWD/examples/sidebar.html" .gridlines 800`を実行する。
4. またはprobe.jsをページのコンソールに貼り付けて`window.__gridlines()`を実行する。

## 変更履歴

- 2026-12-27: 初回登録
