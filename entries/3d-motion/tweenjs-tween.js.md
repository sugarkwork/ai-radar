---
name: "tween.js"
genre: "3d-motion"
url: "https://github.com/tweenjs/tween.js"
repo: "tweenjs/tween.js"
license: "unknown"
stars: 10178
language: "TypeScript"
created: "2010-05-28"
updated: "2026-11-27"
forks: 1401
open_issues: 13
commits_30d: 43
commit_cadence: "daily"
commits_90d: 86
size_kb: 18555
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/renproton/status/2129273503337877746"]
fetched_at: "2026-12-06T02:40:23.429241+00:00"
---

# tween.js

## 出来ること

- 公式READMEは、オブジェクトのプロパティを補間するJavaScript（TypeScript）製のtweenエンジンと説明している。例では座標オブジェクトを1秒で目標値へ補間し、Quadratic.InOutのeasingを指定して、更新時にCSS transformを設定する。READMEの説明では、独自のアニメーションループを持たず、既存のループへ組み込める。CSS単位の付与と色補間は行わない。

## 目的・背景

- アニメーションの値の補間を担い、描画やアニメーションループとの統合方法を利用側で選べるようにする。

## 依存関係

- READMEに必須の外部依存関係の記載はない。

## 実行条件

- READMEの例はブラウザーのHTML moduleで、unpkgから@tweenjs/tween.js 23.1.3のES moduleを読み込み、requestAnimationFrameでtween.update(time)を呼び出す。例の動作は独立検証していない。

対応言語: READMEとAPIの説明対象言語は確認できず不明。（出典: https://github.com/tweenjs/tween.js）
日本語対応: 不明。READMEの記載言語や作例から、APIの利用者向け日本語対応は判断できない。（出典: https://github.com/tweenjs/tween.js）

## 最短手順

- HTML moduleでTweenとEasingを読み込み、座標オブジェクトを作る。new Tween(coords).to({x:300,y:200},1000).easing(Easing.Quadratic.InOut)で補間を設定し、onUpdateでcoordsをCSS transformへ反映してstart()する。requestAnimationFrameのループ内でtween.update(time)を呼ぶ。これは公式READMEに示された手順。

## 変更履歴

- 2026-12-06: 初回登録
