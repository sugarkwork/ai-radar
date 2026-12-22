---
name: "AI Comic Builder"
genre: "video-gen"
url: "https://github.com/hym55gzkhj-alt/AIComicBuilder"
flags: ["unverified"]
risk_notes: "READMEの手動ビルド手順は別の twwch/AIComicBuilder を参照し、Dockerイメージも twwch/aicomicbuilder を指定する。対象リポジトリとの対応関係は不明。日本語の多言語対応は記載されているが、入力・生成の対応範囲は不明。"
repo: "hym55gzkhj-alt/AIComicBuilder"
stars: 0
forks: 0
open_issues: 0
size_kb: 90097
language: "unknown"
created: "2026-11-16"
updated: "2026-11-17"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/CY160909/status/2122547903524716799"]
fetched_at: "2026-12-22T13:35:52.705156+00:00"
---

# AI Comic Builder

## 出来ること

- README v0.2.3によると、TXT・DOCX・PDFの台本を取り込み、人物抽出、分集、人物の四視図、絵コンテ、参考フレーム、動画プロンプト、動画生成、字幕付き合成を進められる。ショット単位でプロンプト編集やフレーム差し替えが可能とされる。

## 目的・背景

- 台本からアニメ動画までの制作工程を管理するWebアプリ。READMEでは工程ごとの個別実行・一括生成と、絵コンテの複数バージョン比較を説明している。

## 依存関係

- README記載の構成はNext.js 16、React 19、SQLite、Drizzle ORM、pnpm。動画合成にはFFmpegを使用する。AIモデル供給元はプロジェクト単位で設定可能とされる。

## 実行条件

- READMEはNode.js 18以上、pnpm、動画合成用FFmpegを指定する。Docker例はポート3000とdata・uploadsの永続化を使用する。モデル供給元は起動後に設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのローカル手順は pnpm install → pnpm drizzle-kit push → pnpm dev。Docker Compose例ではREADME記載のサービス定義を docker-compose.yml に保存し、docker compose up -d を実行する。掲載イメージの出所と対象版の対応は不明。

## 変更履歴

- 2026-12-22: 初回登録
