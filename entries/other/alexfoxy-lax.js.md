---
name: "lax.js"
genre: "other"
url: "https://github.com/alexfoxy/lax.js"
repo: "alexfoxy/lax.js"
license: "MIT"
stars: 10443
language: "JavaScript"
created: "2019-03-12"
updated: "2025-05-21"
forks: 478
open_issues: 20
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 5085
archived: true
flags: ["unverified"]
risk_notes: "READMEに作者が保守を継続できずプロジェクトをアーカイブした旨が記載されています。作者は当時も動作すると認識している一方、より新しい代替手段がある可能性を述べています。現在の実用性は未確認です。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/RealMarvelX/status/2130687026361967029"]
fetched_at: "2026-12-28T23:51:09.081589+00:00"
---

# lax.js

## 出来ること

- スクロール位置、マウス位置、時刻などの値をドライバーとして、HTML要素のCSSプロパティをアニメーションできます。プリセットの利用、値の補間、イージング、慣性、独自CSSバインディングに対応するとREADMEに記載されています。

## 目的・背景

- スクロールに連動した滑らかなアニメーションを作るための、軽量なバニラJavaScriptライブラリとして説明されています。README冒頭にアーカイブ告知があります。

## 依存関係

- READMEの導入例は npm または yarn で lax.js を追加する方法と、HTMLからスクリプトを読み込む方法を示しています。依存パッケージの一覧や対応環境の詳細は、提示されたREADME本文からは確認できません。

## 実行条件

- JavaScriptから `lax.init()` を呼び、`lax.addDriver()` でアニメーション値を返すドライバーを設定し、`lax.addElements()` で対象要素とアニメーションを指定します。ドライバー関数は毎フレーム呼ばれるため、計算を軽く保つようREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、`npm install lax.js` または `yarn add lax.js` で導入して `import lax from 'lax.js'` と読み込みます。初期化後、`lax.addDriver('scrollY', () => window.scrollY)` でスクロール値を登録し、`lax.addElements()` にセレクター、ドライバー名、CSSプロパティと値マップを渡します。HTMLクラスでプリセットを使う例もREADMEにあります。

## 変更履歴

- 2026-12-29: 初回登録
