---
name: "DouK-Downloader"
genre: "other"
url: "https://github.com/JoeanAmier/TikTokDownloader"
repo: "JoeanAmier/TikTokDownloader"
license: "GPL-3.0"
stars: 18486
language: "JavaScript"
created: "2022-10-10"
updated: "2026-12-17"
forks: 2950
open_issues: 61
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 4
size_kb: 33522
archived: false
flags: ["unverified"]
risk_notes: "投稿文にある「権利を持つお気に入り作品」の取得条件は、確認したREADMEでは明記されていません。READMEはアカウントの公開・いいね・お気に入り作品のダウンロードを機能として挙げていますが、個々の取得可否や権利条件は不明です。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138908088480546935"]
fetched_at: "2027-01-01T12:15:44.827967+00:00"
---

# DouK-Downloader

## 出来ること

- 公式READMEは、抖音・TikTokの動画や画像作品のダウンロード、アカウント作品の一括取得、既取得ファイルの自動スキップ、アカウント作品の増分ダウンロードを機能として掲載しています。投稿文の「自分が公開した作品」や「お気に入り」の取得条件はREADMEの記載だけでは個別に確定できません。

## 目的・背景

- DouK-Downloaderは抖音 / TikTok向けの作品ダウンロード・データ収集ツールです。READMEには歴史的なプロジェクト名としてTikTokDownloaderと記載されています。

## 依存関係

- ソースから実行する場合、READMEはPython 3.12以上と、pipでの依存モジュール導入またはuvによる環境同期を案内しています。Node.jsは任意依存として記載されていますが、該当機能の説明は取り消し線付きです。

## 実行条件

- READMEはWindows 10以上およびmacOS向けのビルド済み実行ファイルを案内しています。macOS版は未署名のため、初回起動時の制限に関する注意があります。ソース実行ではPython 3.12以上が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソース実行の場合、READMEの手順は依存関係をpipまたはuvで導入して起動し、Cookieを設定した後、端末対話モードから「批量下载链接作品」を選び、作品リンクを入力する流れです。pipの場合は `pip install -i https://pypi.tuna.tsinghua.edu.cn/simple -r requirements.txt` の後に `python main.py`、uvの場合は `uv sync --no-dev` の後に `uv run main.py` と記載されています。

## 変更履歴

- 2027-01-01: 初回登録
