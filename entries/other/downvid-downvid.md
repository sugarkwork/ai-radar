---
name: "DownVid"
genre: "other"
url: "https://github.com/Downvid/downvid"
repo: "Downvid/downvid"
stars: 2103
forks: 244
open_issues: 4
size_kb: 82510
language: "Go"
created: "2026-08-22"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 94
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xGky/status/2135019710034968887"]
fetched_at: "2026-12-22T03:17:59.825689+00:00"
---

# DownVid

## 出来ること

- 公式READMEによると、動画リンクや共有文を貼り付けて解析し、動画・音声・字幕を選んでダウンロードできるデスクトップアプリ。画質やフレームレート別の形式選択、キュー管理、再開、字幕選択、第三者プラグインによるサイト拡張を説明している。READMEにはYouTube、Bilibili、抖音、小红书などの対応サイトも列挙されている。これらはプロジェクト側の説明で、個別サイトや機能の動作を独立確認したものではない。

## 目的・背景

- 動画ダウンロード用のオープンソースGUIとして案内されている。READMEはDownVidをyt-dlpのGUIと説明し、解析・ダウンロード等をローカルで行うとしている。利用者は著作権や各プラットフォームの規則を守るようREADMEで案内されている。

## 依存関係

- READMEの技術スタックにはyt-dlp、FFmpeg、任意のaria2cが記載されている。READMEによると、yt-dlpとFFmpegは事前インストール不要で、アプリが既存のものを優先利用し、なければ設定画面から取得できる。

## 実行条件

- README記載の配布対象はmacOS 11以降、Windows 10/11 x64、Linux x64/arm64。ソースからのビルド要件としてNode.js 22以上、pnpm 8以上、Go 1.27.3以上、Wails CLI v2.16を挙げている。記載内容の実機動作は独立確認していない。

対応言語: READMEはUIの言語として簡体字中国語、英語、トルコ語を記載。機能の入力・出力言語については明示なし。（出典: https://github.com/Downvid/downvid）
日本語対応: UIの対応言語一覧に日本語は記載されていないが、日本語UIの非対応を明示した記述はない。動画・音声等の機能上の日本語対応もREADMEでは不明。（出典: https://github.com/Downvid/downvid）

## 最短手順

- 公式READMEの案内では、リリースページからOSに合うインストーラーまたはポータブル版を取得して起動し、動画リンクまたは共有文を貼り付けて解析、希望する形式を選んでダウンロードする。依存ツールが不足している場合は「設定 → 运行依赖」から取得する手順が記載されている。

## 変更履歴

- 2026-12-22: 初回登録
