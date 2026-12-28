---
name: "Castle editor"
genre: "other"
url: "https://github.com/gokayfem/castle-editor"
repo: "gokayfem/castle-editor"
license: "unknown"
stars: 16
language: "JavaScript"
created: "2026-12-27"
updated: "2026-12-27"
forks: 2
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 1824
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2137232051304534324"]
fetched_at: "2026-12-28T11:32:55.632972+00:00"
---

# Castle editor

## 出来ること

- ブラウザー上で城のパーツを配置・削除・移動し、サイズや高さを調整できます。壁、塔、門、橋、窓、建物、控え壁、階段、バルコニー、ドック、地形などを編集でき、同じ城で40種類のスタイルを切り替えられます。クリック前に配置結果をプレビューし、クリックすると確定します。

## 目的・背景

- READMEでは、城の編集状態をデータとして扱い、パーツ配置時に適合位置を計算して編集内容をプレビュー・確定する仕組みを説明しています。

## 依存関係

- README記載の描画基盤はthree.jsです。

## 実行条件

- 配布物の`dist/index.html`は単一ファイルのアプリで、Webサーバーから開けます。ビルドは`npm ci`の後に`node build.mjs`を実行します。対話操作のテストにはWebGL 2対応のChromeを使うようREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub Pagesのエディターを開き、「Start from → Crown Harbour」で開始します。パーツを選んで城を指すと配置プレビューが表示され、クリックで追加・切削します。Landで地形を整え、選択後にスライダーやハンドルで調整できます。開発時は`npm ci`、`node build.mjs`を実行し、`python3 -m http.server 8123 --directory dist`で配信できます。

## 変更履歴

- 2026-12-28: 初回登録
