---
name: "pixel-diorama"
genre: "3d-motion"
url: "https://github.com/Zyl857857/pixel-diorama"
repo: "Zyl857857/pixel-diorama"
license: "unknown"
stars: 9
language: "HTML"
created: "2026-11-20"
updated: "2026-11-22"
forks: 1
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 45756
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された手順・機能は独立に動作確認していない。リポジトリのライセンスは不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2133796902496002320"]
fetched_at: "2026-12-24T09:15:06.148376+00:00"
---

# pixel-diorama

## 出来ること

- READMEによると、JavaScriptで作られた3Dピクセルシーン9点を含み、各シーンはオフラインで開けるHTMLファイル。ドラッグで視点を回転し、スクロールでズームできる。フル3D操作にはWebGL 2が必要。シーン生成ツール、プレビュー生成、チェック用スクリプトも含む。

## 目的・背景

- ピクセル調の3Dジオラマをブラウザーで探索できるようにし、レシピやソースを使ってシーンを再生成・調整するためのプロジェクト。

## 依存関係

- 生成手順の実行にはNode.js 18以上が必要。ブラウザーでのフル3D操作にはWebGL 2が必要。その他の依存関係はREADMEに記載なし。

## 実行条件

- ダウンロードして展開後、`showcase/index.html`をローカルブラウザーで開く。シーン生成はリポジトリのルートでNode.jsコマンドを実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 18以上を用意し、リポジトリのルートで `node examples/build.cjs dinosaur-valley build/showcase` を実行して展示シーンを生成する。全9点を生成する場合は `node examples/build.cjs --all build/showcase`。確認用スクリプトは `node pixel-diorama/scripts/check.js`。READMEには水位、探索時の衝突、アニメーションループを確認するとある。

## 変更履歴

- 2026-12-24: 初回登録
