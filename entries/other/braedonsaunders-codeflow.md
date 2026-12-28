---
name: "CodeFlow"
genre: "other"
url: "https://github.com/braedonsaunders/codeflow"
repo: "braedonsaunders/codeflow"
license: "MIT"
stars: 5975
language: "HTML"
created: "2025-12-16"
updated: "2026-10-20"
forks: 876
open_issues: 5
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 8257
archived: false
flags: ["unverified"]
risk_notes: "READMEの記載に基づく登録で、機能の実用性や解析精度は独立に検証していません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/shenxiankk/status/2130886726503793005"]
fetched_at: "2026-12-28T05:07:12.164036+00:00"
---

# CodeFlow

## 出来ること

- GitHubリポジトリまたはローカルのコードから、ファイル間の依存関係を示すインタラクティブなグラフを作成します。ノードを選択して依存先を強調表示し、ドラッグやズームで閲覧できます。READMEでは、変更時の影響範囲、Git履歴に基づくファイルの主な貢献者、セキュリティ項目やコードパターンの検出、ヘルススコア、コミット頻度のヒートマップ、PR影響分析、Markdownリンクのグラフ化、各種レポート出力も案内されています。これらはREADMEに記載された機能であり、精度や効果は独立に確認していません。

## 目的・背景

- 新しいコードベースの構造を把握しやすくするため、依存関係や関連情報を視覚化するツールとしてREADMEで紹介されています。作者は、解析をブラウザー内で行いコードを端末から送信しないと説明しています。GitHubリポジトリ解析ではブラウザーからGitHub APIへ直接アクセスするとREADMEに記載されています。

## 依存関係

- READMEによると、リポジトリ全体を複製して `index.html` をブラウザーで開く方法では、`vendor/` 内に同梱された固定バージョンのブラウザー依存関係を読み込むため、ビルドや `npm install` は不要です。ローカルCLIの手順は `npx codeflow .` とされています。

## 実行条件

- README記載のオンライン利用は、CodeFlowのWebページを開いてGitHub URLを貼り付けます。セルフホストではリポジトリを複製して `index.html` を開きます。ローカルファイル解析はブラウザーの「Open Folder」からフォルダーまたはファイルを選択するか、ドラッグ＆ドロップします。公開リポジトリはURLで解析でき、非公開リポジトリには `repo` スコープのGitHub Personal Access Tokenを使う手順が示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載のCodeFlow Webページを開きます。
2. GitHub URLを貼り付けて解析します。
3. ローカルコードの場合は「Open Folder」から対象ファイルまたはフォルダーを選択します。
4. グラフ表示後、ノードを選択して依存関係を確認します。
5. 必要に応じてExportからJSON、Markdown、テキスト、SVG、PDFなどを出力します。

## 変更履歴

- 2026-12-28: 初回登録
