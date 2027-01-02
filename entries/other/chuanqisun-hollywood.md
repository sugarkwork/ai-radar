---
name: "Hollywood"
genre: "other"
url: "https://github.com/chuanqisun/hollywood"
repo: "chuanqisun/hollywood"
license: "unknown"
stars: 1
language: "HTML"
created: "2027-01-01"
updated: "2027-01-01"
forks: 0
open_issues: 0
commits_30d: 22
commit_cadence: "daily"
commits_90d: 24
size_kb: 1309
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明を確認したが、実機での動作や効果は独立検証していない。対象ブラウザはフル機能にChromium系が必要とされており、他ブラウザでの対応範囲は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/itsRyanWm/status/2139149548085740022"]
fetched_at: "2027-01-02T00:49:06.513933+00:00"
---

# Hollywood

## 出来ること

- カメラ、画面共有、マイク、システム音声を並行して録画し、同期した個別トラックとして保存できるとREADMEに記載。カメラのフォーカス・露出・ズーム・ホワイトバランス制御、音声レベル表示とモニタリング、WAVまたは圧縮形式での録音、ローカル保存と一括エクスポートにも対応すると説明されている。

## 目的・背景

- 複数の映像・音声ソースを扱うスタジオ録画をブラウザ上で行うためのオフライン対応レコーダー。READMEでは、デバイスごとの設定保存、録画データのローカル保管、PWAとしてのインストールと更新を挙げている。

## 依存関係

- TypeScript、RxJS、lit-htmlを使用。起動にはNode.js 22以降とnpmが必要。

## 実行条件

- フル機能の利用にはChromium系ブラウザが必要とREADMEに記載。MediaRecorder、UVCカメラ制御、OPFS、File System Access APIの対応が理由として挙げられている。他ブラウザでの機能範囲はREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得して `npm install`、続けて `npm run dev` を実行し、Viteが表示するローカルURLを開く。既定のアプリパスは `/recorder/`。

## 変更履歴

- 2027-01-02: 初回登録
