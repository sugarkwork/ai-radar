---
name: "Velocity"
genre: "other"
url: "https://github.com/julianshapiro/velocity"
repo: "julianshapiro/velocity"
license: "MIT"
stars: 17185
language: "JavaScript"
created: "2014-04-09"
updated: "2020-10-24"
forks: 1507
open_issues: 40
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 8139
archived: false
flags: ["unverified"]
risk_notes: "READMEはvelocityjs.orgのドキュメントがV1向けで、V2 betaの最新情報にはWikiを使うよう案内している。記載の利用企業数や性能比較はREADME内の作者側の説明で、独立確認はしていない。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/RealMarvelX/status/2130687026361967029"]
fetched_at: "2026-12-28T23:51:25.082607+00:00"
---

# Velocity

## 出来ること

- READMEでは、VelocityをjQueryの$.animate()に代わる、単体で使えるアニメーションライブラリと説明している。変更履歴には要素単位・全体の一時停止と再開、カスタムtweenやeasingなどが記載されている。これらはREADME上の説明で、ここでは実機で動作確認していない。

## 目的・背景

- UIアニメーションを実装するためのJavaScriptライブラリ。READMEは、単純な演出にはCSS transitions、より多機能なモーション設計にはVelocityを使うという位置づけを示している。

## 依存関係

- READMEは単体利用の案内を掲載している。jQueryやZeptoで`.velocity(...)`の連鎖呼び出しを使う場合は、それらのライブラリの後にVelocityを読み込むよう記載されている。

## 実行条件

- READMEにはCDNからの読み込みとnpmでの導入例がある。READMEはV2 beta向けの案内で、velocityjs.orgのドキュメントはV1向けとして、V2 betaの最新ドキュメントには公式Wikiを参照するよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmを使う場合は`npm install velocity-animate@beta`。CDNを使う場合はREADME掲載のVelocity 2.0系スクリプトをHTMLに読み込む。jQueryまたはZeptoとの連鎖呼び出しでは、Velocityをそれらの後に読み込む。

## 変更履歴

- 2026-12-29: 初回登録
