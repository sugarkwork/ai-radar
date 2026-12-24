---
name: "AI Sprite Animator"
genre: "other"
url: "https://github.com/zxc02621948-sketch/ai-sprite-animator"
repo: "zxc02621948-sketch/ai-sprite-animator"
license: "MIT"
stars: 2
language: "JavaScript"
created: "2026-07-07"
updated: "2026-07-07"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 3195
archived: false
flags: ["unverified"]
risk_notes: "READMEは動画から切り出したフレームの一貫性や高フレーム数での品質を説明していますが、独立した動作・品質確認はありません。対応ブラウザや必要なブラウザの詳細条件もREADMEに明記されていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Maxdkhye/status/2135737062532001921"]
fetched_at: "2026-12-24T06:22:03.066093+00:00"
---

# AI Sprite Animator

## 出来ること

- 緑幕のアニメーション動画からフレームを抽出し、クロマキー処理、共通範囲へのトリミング、グリッド配置を行って、透明PNGスプライトシートとJSON座標データを出力する。区間選択、フレーム数・列数の指定、正反ループ出力、プレビューに対応するとREADMEに記載されています。

## 目的・背景

- 作者は、AIでフレームごとに画像を生成する際にキャラクターの見た目が揺れる問題に対し、連続した緑幕動画からフレームを切り出す方法を提案しています。一貫性や高フレーム数での品質に関する説明はREADMEにある作者の主張で、独立検証済みの結果ではありません。

## 依存関係

- READMEによると、ブラウザ標準の動画デコードとcanvasを使い、処理はブラウザ内で行われます。ローカル実行には静的サーバーが必要で、READMEにはNode.jsの`serve.js`実行方法とWindows用`run.bat`が記載されています。

## 実行条件

- オンラインデモまたはローカルで利用できます。入力形式としてmp4（H.264）またはwebmが案内されています。対応ブラウザの具体的な一覧やバージョン条件はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載のライブデモを開く。2. 緑幕動画を読み込む。3. フレーム数を選び、必要に応じて区間やクロマキー設定を調整し、正反ループを指定する。4. Generateを実行し、透明PNGとJSONをダウンロードする。

## 変更履歴

- 2026-12-24: 初回登録
