---
name: "bezier-easing"
genre: "link-inspiration"
url: "https://github.com/gre/bezier-easing"
repo: "gre/bezier-easing"
license: "MIT"
stars: 1900
language: "JavaScript"
created: "2013-12-18"
updated: "2026-12-30"
forks: 148
open_issues: 2
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 37
size_kb: 644
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/AKhomssi/status/2138423387794075890"]
fetched_at: "2026-12-31T21:01:19.018920+00:00"
---

# bezier-easing

## 出来ること

- 制御点P1.x、P1.y、P2.x、P2.yから三次ベジェ曲線のイージング関数を定義し、xに対応する補間値yを計算する。READMEはCSS Transitionsの`cubic-bezier()`に相当すると説明している。

## 目的・背景

- READMEによると、ベジェ曲線上のX座標を求める効率的な実装は容易ではなく、このライブラリは二分探索、ニュートン法、サンプリングを含むヒューリスティックで性能と精度を重視している。

## 依存関係

- READMEの利用例はJavaScriptでライブラリを呼び出す。追加の実行時依存関係についてREADMEに記載はない。

## 実行条件

- JavaScriptプロジェクトで使用するライブラリ。READMEはnpmでの導入を案内している。詳細な対応環境やバージョン条件はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `BezierEasing(P1.x, P1.y, P2.x, P2.y)`で関数を作成し、返された関数にxを渡して補間値を得る。例では`BezierEasing(0, 0, 1, 0.5)`に`0.5`を渡すと`0.3125`を返す。xが[0,1]の範囲外の場合はクランプされる。

## 変更履歴

- 2026-12-31: 初回登録
