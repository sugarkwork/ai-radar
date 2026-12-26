---
name: "Strand · 3D Annotation"
genre: "other"
url: "https://github.com/aRySt0cat/3d-annotation"
repo: "aRySt0cat/3d-annotation"
license: "unknown"
stars: 28
language: "TypeScript"
created: "2026-12-20"
updated: "2026-12-20"
forks: 2
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 629
archived: false
flags: ["unverified"]
risk_notes: "READMEにライセンスの記載がなく、利用・再配布条件は確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/watasida_yoo/status/2136655860374098119"]
fetched_at: "2026-12-26T16:18:04.005556+00:00"
---

# Strand · 3D Annotation

## 出来ること

- ブラウザ上で3Dモデルを表示し、ピンや線、ポリゴン選択などで注釈を付け、問題点と修正案を記録する。注釈には視点や表示設定も保存され、後から同じ状態を再確認できる。注釈JSONの書き出しと読み込みにも対応する。

## 目的・背景

- 3Dモデルの気になる箇所と修正案を、モデル上の位置や選択範囲に結び付けて記録・共有するためのローカルアプリ。

## 依存関係

- Node.js 22以上とWebGL 2対応ブラウザが必要。

## 実行条件

- README記載の起動手順は、リポジトリをcloneし、`npm ci`の後に`npm start`を実行する。保存データは起動したパソコンに置かれ、外部サービスは不要とREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 22以上とWebGL 2対応ブラウザを用意する。
2. リポジトリをcloneしてプロジェクトフォルダへ移動し、`npm ci`を実行する。
3. `npm start`で起動する。
4. 「モデルを開く」からFBX、GLB、OBJを読み込む。
5. ツールで場所や範囲を指定し、問題点と修正案を入力して「注釈を保存」を押す。

## 変更履歴

- 2026-12-26: 初回登録
