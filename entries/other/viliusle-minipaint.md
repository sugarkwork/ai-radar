---
name: "miniPaint"
genre: "other"
url: "https://github.com/viliusle/miniPaint"
flags: ["unverified"]
risk_notes: "READMEによるとコードはMITライセンスだが、AIモデルには個別のライセンスがある。各モデルの利用条件は添付READMEだけでは確定できない。 GitHub APIでライセンスを確認できていません。"
repo: "viliusle/miniPaint"
stars: 3532
forks: 824
open_issues: 3
size_kb: 37414
language: "JavaScript"
created: "2013-07-30"
updated: "2026-12-23"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136257617186197509"]
fetched_at: "2026-12-25T05:04:23.848967+00:00"
---

# miniPaint

## 出来ること

- READMEでは、レイヤーやマスクを使った画像編集、PSDの読み書き、AIによる背景除去・物体除去・4倍アップスケールを案内している。PNG、JPG、WEBP、AVIFなどへの書き出しにも対応すると記載。

## 目的・背景

- ブラウザーで写真や画像を編集するためのオープンソースツール。作者は画像をサーバーへ送信せず、AI処理もブラウザー内で実行すると説明している。

## 依存関係

- 開発時はREADMEに従って npm install を実行する。個別の依存パッケージは添付READMEに記載されていない。

## 実行条件

- READMEはChrome、Edge、Firefox、Safari、Operaなどの現行ブラウザーを挙げている。同じファイルへの保存にはFile System Access APIを使用し、利用可能な場合はWebGPUでAI処理を高速化する。開発用テストにはインストール済みのChromeを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. https://viliusle.github.io/miniPaint/ を開く。
2. 画像を開くかドラッグ＆ドロップする。
3. 選択ツールや画像メニューから編集機能を使う。
4. 対応形式で書き出す。
開発用には npm install の後、npm run server を実行する。

## 変更履歴

- 2026-12-25: 初回登録
