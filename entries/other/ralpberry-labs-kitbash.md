---
name: "kitbash"
genre: "other"
url: "https://github.com/Ralpberry-Labs/kitbash"
repo: "Ralpberry-Labs/kitbash"
license: "MIT"
stars: 42
language: "JavaScript"
created: "2026-10-08"
updated: "2026-12-02"
forks: 3
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 3
size_kb: 280
archived: false
flags: ["unverified"]
risk_notes: "投稿はコンポーネント数を「180+」とするが、READMEでは187個。READMEではNode.js 18+が開発サーバーとテストの条件で、静的サーバーからindex.htmlを開く方法も記載。自由配置フレームは固定ピクセル位置で、小画面では再配置されない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/awe0_io/status/2123975244587376949"]
fetched_at: "2026-12-26T07:38:25.152204+00:00"
---

# kitbash

## 出来ること

- ブラウザ上のキャンバスに187個のコンポーネントを配置し、移動・サイズ変更・編集できます。レイヤーやページの管理、オートレイアウト、Tailwindクラス編集に対応。ページまたは選択範囲をHTML、React (JSX)、Vue SFC、HTMLページとして書き出せます。

## 目的・背景

- READMEでは、UIの見た目を描くデザインツールと実行環境に依存するページビルダーの中間を目指すと説明しています。キャンバスはDOMで構成され、書き出し内容は表示内容に対応するとしています。

## 依存関係

- READMEは依存関係なしと記載。キャンバス内のページは同一オリジンiframe上でTailwind Play CDNを利用します。

## 実行条件

- 開発サーバーとテストにはNode.js 18以上が必要です。静的サーバー経由でindex.htmlを開く方法も記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順: `git clone https://github.com/Ralpberry-Labs/kitbash.git`、`cd kitbash`、`npm run dev`。または静的サーバーから`index.html`を開きます。エディタではコンポーネントをドラッグして配置し、編集後にHTML・JSX・Vue SFCなどで書き出します。

## 変更履歴

- 2026-12-26: 初回登録
