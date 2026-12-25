---
name: "excalidraw-animate"
genre: "other"
url: "https://github.com/dai-shi/excalidraw-animate"
repo: "dai-shi/excalidraw-animate"
license: "MIT"
stars: 2134
language: "TypeScript"
created: "2020-05-16"
updated: "2026-10-22"
forks: 148
open_issues: 15
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 25916
archived: false
flags: ["unverified"]
risk_notes: "READMEではWebM書き出しは完全ではないとされ、期待どおり動かない場合は画面録画を使うよう案内されています。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/awe0_io/status/2136369130190385319"]
fetched_at: "2026-12-25T23:23:53.983135+00:00"
---

# excalidraw-animate

## 出来ること

- Excalidrawの図をアニメーション化する外部ツールです。単一の`.excalidraw`または`.json`ファイル、複数アイテムを含む`.excalidrawlib`、Excalidraw共有リンク、ライブラリファイルへの直接リンクを読み込めます。

## 目的・背景

- 図形や線などの作成過程をアニメーションとして見せたい場合に使えます。READMEは、要素に明示的なアニメーション順序がない場合の扱いや、グループ内の時間設定も説明しています。

## 依存関係

- READMEに実行時の依存関係の記載はありません。

## 実行条件

- README記載の利用方法は、公開Webツールを開いてファイルまたはURLを読み込む方法です。ローカル実行のOSや必要環境はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Excalidrawで図を`.excalidraw`または`.json`として保存するか、ライブラリを`.excalidrawlib`として書き出す。2. README記載のWebツールを開き、**Load File**または**Load Library**でファイルを選ぶ。共有リンクやライブラリへの直接リンクは入力欄に貼り、**Animate!**を押す。要素ごとの既定時間は500ms、グループは合計5秒をメンバーに分配し、Durationで変更できます。

## 変更履歴

- 2026-12-25: 初回登録
