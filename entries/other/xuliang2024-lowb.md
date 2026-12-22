---
name: "Lowb.cc"
genre: "other"
url: "https://github.com/xuliang2024/lowb"
flags: ["unverified"]
risk_notes: "READMEはSource-Availableと表記。具体的なライセンス条件は添付資料では確認できない。価格・在庫・稼働率の正確性は独立検証していない。公開リポジトリに収集用バックエンドは含まれず、既定のローカル動作はデモデータを使用する。 GitHub APIでライセンスを確認できていません。"
repo: "xuliang2024/lowb"
stars: 877
forks: 103
open_issues: 0
size_kb: 1209
language: "TypeScript"
created: "2026-12-16"
updated: "2026-12-21"
archived: false
license: "unknown"
commits_30d: 6
commits_90d: 6
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/linfeng733/status/2134955834539114908"]
fetched_at: "2026-12-21T13:02:22.780682+00:00"
---

# Lowb.cc

## 出来ること

- 作者の説明では、AIサブスクリプションやAPI中継サービスの価格・在庫・保証条件の比較、価格履歴と中継站の稼働状況の閲覧ができる。CLIから商品検索、候補比較、中継站一覧の取得も行える。

## 目的・背景

- 分散した公開価格情報を比較しやすくするためのツール。公開リポジトリはReact・Viteのフロントエンド、デモデータ層、CLI配布ファイルを提供する。作者によると収集・分類・監視のバックエンドは非公開。購入や保証は原サイトで確認する必要がある。

## 依存関係

- フロントエンドはReact 18、TypeScript、Vite。CLIは作者によると単一ファイルで追加依存パッケージ不要。

## 実行条件

- CLIはNode.js 18以上またはBun。READMEでは公開検索にAPIキー不要と説明している。フロントエンドは既定でデモモード。公開APIに接続する場合はVITE_DATA_MODE=apiとVITE_API_TARGETを設定する。OS要件は添付READMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのローカル起動手順は以下。既定ではデモデータを表示する。
```bash
git clone https://github.com/xuliang2024/lowb.git
cd lowb
npm install
npm run dev
```
公開APIを使う場合は `.env.example` を `.env.local` にコピーし、`VITE_DATA_MODE=api` と接続先 `VITE_API_TARGET` を設定して再起動する。CLI導入後の検索例は以下。
```bash
lowb catalog --q "chatgpt" --stock in_stock --format md
lowb relays list --online-only --sort latency_asc --format md
```
READMEにはCLIインストール用のリモートシェルスクリプトも掲載されている。実行内容を確認してから利用する。

## 変更履歴

- 2026-12-22: 初回登録
