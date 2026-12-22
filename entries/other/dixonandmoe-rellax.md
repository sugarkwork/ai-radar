---
name: "Rellax"
genre: "other"
url: "https://github.com/dixonandmoe/rellax"
flags: ["unverified"]
risk_notes: "元投稿はMotionのlayoutIdによるタブ切り替えを説明している。対象リポジトリのRellaxはスクロール連動のパララックスライブラリで、当該手順への対応はREADMEで確認できない。"
repo: "dixonandmoe/rellax"
stars: 7113
forks: 823
open_issues: 77
size_kb: 235
language: "HTML"
created: "2016-02-29"
updated: "2024-08-24"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/naka_1717/status/2134536783329190394"]
fetched_at: "2026-12-21T10:54:35.595119+00:00"
---

# Rellax

## 出来ること

- スクロール位置に応じて要素を異なる速度で移動させる。要素別・画面幅別の速度、中央配置、横方向の動作、スクロール対象の指定を設定できる。

## 目的・背景

- Webページにパララックス効果を追加するためのJavaScriptライブラリ。READMEでは軽量なバニラJavaScript実装と説明されている。

## 依存関係

- npm、Yarn、CDNまたはローカルのJavaScriptファイルから導入できる。追加の実行時依存関係はREADMEに記載なし。

## 実行条件

- 対象HTML要素とRellaxのスクリプトを用意する。ReactではDOMノードを直接渡す方法も示されている。対応ブラウザーの具体的なバージョンは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載のCDNから rellax.min.js を読み込む。
2. 対象要素に class="rellax" を付け、必要なら data-rellax-speed="7" を指定する。
3. スクリプト読み込み後に `var rellax = new Rellax('.rellax');` を実行する。
4. ページをスクロールして動きを確認する。

## 変更履歴

- 2026-12-22: 初回登録
