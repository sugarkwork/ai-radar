---
name: "Night Shift"
genre: "other"
url: "https://github.com/crepzieee/night-shift"
repo: "crepzieee/night-shift"
license: "MIT"
stars: 1
language: "JavaScript"
created: "2026-12-12"
updated: "2026-12-21"
forks: 0
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 8039
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、npm run buildがゲーム追加前のウェブサイトをdist/index.htmlに書き込み、現在のゲームを削除すると説明されている。ビルド前に現行ファイルを退避する必要がある。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/BeyondTheBoxCN/status/2138485298346487891"]
fetched_at: "2026-12-31T09:16:54.721788+00:00"
---

# Night Shift

## 出来ること

- Three.js製のインタラクティブな3Dウェブサイト。スクロール連動の導入シーン、灯台の部屋、天体望遠鏡・ラジオ・ログブック・信号灯などを含む。ゲームにはオープンワールドの航海モードと灯台防衛モードがある。島・船・サメ・小道具はBlenderのPythonスクリプトでモデリングし、コンパクトな頂点データとしてページに格納されている。READMEは、シェーダーによる海面表現、コード生成テクスチャ、Web Audio APIによる音生成、部屋の静的オブジェクトの描画統合について実装箇所と概要を記載している。

## 目的・背景

- 灯台守がいなくなった後も機能し続ける灯台を舞台にした、オリジナルの3Dウェブサイトとゲーム。

## 依存関係

- READMEに記載されたビルド手順はnpm installとnpm run build。Three.jsを使用することは記載されているが、依存パッケージの詳細はREADME本文から確認できない。

## 実行条件

- ブラウザでホスト版を開くか、dist/index.htmlをブラウザで開く。READMEは現行ページを約8 MBの単一HTMLファイルと説明している。共有ログブックと信号灯メッセージはホスト版のみで利用でき、ローカルでは各自のブラウザに保存される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の方法では、dist/index.htmlをブラウザで開く。ソースからビルドする場合はnpm installの後にnpm run buildを実行する。ただし、このビルドはゲーム追加前のウェブサイトでdist/index.htmlを上書きしてゲームを削除するため、現在のファイルを先にコピーまたはコミットする。

## 変更履歴

- 2026-12-31: 初回登録
