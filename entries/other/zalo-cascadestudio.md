---
name: "Cascade Studio"
genre: "other"
url: "https://github.com/zalo/CascadeStudio"
repo: "zalo/CascadeStudio"
license: "MIT"
stars: 1520
forks: 184
open_issues: 31
size_kb: 218796
language: "JavaScript"
created: "2020-07-23"
updated: "2026-10-19"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/hsianghui/status/2134922699227185369"]
fetched_at: "2026-12-21T16:40:35.594187+00:00"
---

# Cascade Studio

## 出来ること

- 公式READMEによると、ブラウザーでJavaScriptまたはOpenSCADを使って3Dモデルを作成し、リアルタイムに表示できる。プリミティブ、ブーリアン演算、スイープ、ロフト、フィレットなどの機能、STEP・IGES・STLの読み込みとSTEP・STL・OBJへの書き出し、モデル履歴タイムライン、URLでのコード共有、保存・読み込み、`window.CascadeAPI`によるプログラム制御を挙げている。これらはREADMEに記載された作者の機能説明で、実機検証はしていない。

## 目的・背景

- READMEは「ブラウザー内のライブスクリプト式CADカーネルおよびIDE」と説明し、コードで3Dモデルを作成する用途を示している。

## 依存関係

- READMEのローカル起動手順ではnpmを使う。提示されたREADME本文からは、具体的なパッケージ依存関係やバージョン条件を確認できない。

## 実行条件

- README記載のQuick Startは、リポジトリで`npm install`、`npm run build`を実行し、`npx http-server ./packages/cascade-studio/dist -p 8080 -c-1`で配信してブラウザーで開く手順。必要なNode.js/npmのバージョンやブラウザー要件は提示された本文に記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得してプロジェクトディレクトリで次を実行し、ブラウザーからローカルの8080番ポートを開く。

```bash
npm install
npm run build
npx http-server ./packages/cascade-studio/dist -p 8080 -c-1
```

## 変更履歴

- 2026-12-22: 初回登録
