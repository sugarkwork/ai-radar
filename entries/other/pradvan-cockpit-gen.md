---
name: "cockpit-gen"
genre: "other"
url: "https://github.com/pradvan/cockpit-gen"
repo: "pradvan/cockpit-gen"
license: "MIT"
stars: 19
language: "JavaScript"
created: "2026-12-07"
updated: "2026-12-27"
forks: 1
open_issues: 0
commits_30d: 95
commit_cadence: "daily"
commits_90d: 95
size_kb: 58390
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131969868706586643"]
fetched_at: "2026-12-27T03:59:05.074245+00:00"
---

# cockpit-gen

## 出来ること

- 作者のREADMEによると、2Dゲーム向けに宇宙船コックピットのピクセルアートを生成します。コックピットは機体タイプ別に用意され、ゲーム側で背後の世界を描画できる透過ガラスを備えます。被弾によるガラスのひび・破損、火災、煙、計器の故障や火花、修理演出、起動シーケンス、複数の機体の爆発・破壊表現も説明されています。ブラウザーのlabでインストールなしに試せるとREADMEにあります。

## 目的・背景

- 作者は、自身のゲームに使うコックピット描画エンジンとして説明しています。READMEでは、手描きのピクセルアートとコードによる描画を組み合わせ、機体ごとの窓・計器盤・操作系を表現するとしています。

## 依存関係

- READMEは「One file, no dependencies」と説明し、ゲームには `bundle/cockpit.mjs` をコピーして使う手順を示しています。

## 実行条件

- README掲載の利用例はJavaScriptのES module形式で `createCockpit` をimportし、`cockpit.ready` の完了後に各フレームで `cockpit.update(dtMs)` を呼び、`cockpit.canvas` をゲーム画面に描画します。実行環境の対応バージョンやブラウザー要件はREADME抜粋に明記されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの `bundle/cockpit.mjs` をゲームにコピーします。
2. `import { createCockpit } from "./cockpit.mjs"` で読み込みます。
3. `const cockpit = createCockpit({ ship: "cockpit6", seed: 1234 });` のように生成し、`await cockpit.ready` を待ちます。
4. 毎フレーム `cockpit.update(dtMs)` を呼び、`cockpit.canvas` をゲームの上に描画します。被弾は例として `cockpit.hitFrom("missile", Math.PI / 4)` で通知できます。

## 変更履歴

- 2026-12-27: 初回登録
