---
name: "WxCleaner"
genre: "other"
url: "https://github.com/yqxie1991/WxCleaner"
repo: "yqxie1991/WxCleaner"
license: "MIT"
language: "Python"
created: "2026-01-06"
updated: "2026-08-20"
forks: 136
open_issues: 7
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 5778
archived: false
flags: ["unverified"]
risk_notes: "README 所称“确保 100% 准确率”及“极速”等效果未独立验证。X 投稿提及 v1.1.0 及 v1.0.0 启动崩溃，但所附 README 未提供版本对应信息，无法据此确认该版本提醒。"
stars: 1376
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/bkdgiffug/status/2124151849498378428"]
fetched_at: "2026-12-26T13:49:39.932643+00:00"
---

# WxCleaner

## 出来ること

- 微信の受信ファイルを指定フォルダからスキャンし、ファイルサイズ、先頭部分のハッシュ、全体のハッシュを使って重複ファイルを識別するとREADMEに記載されています。結果にはパス、サイズ、更新日時などが表示され、削除候補は既定でパスの短いファイルを残すようにマークされます。選択したファイルはシステムのごみ箱へ移動します。これらの機能はREADMEの説明に基づき、独立した動作確認はしていません。

## 目的・背景

- 微信の受信ファイル内にある重複項目を見つけ、ユーザーが選んだファイルを整理するためのデスクトップツールです。

## 依存関係

- README記載の主な依存関係はttkbootstrap、send2trashです。GUIはTkinterベースで、Windows実行ファイルの構築にはPyInstallerを使うと説明されています。

## 実行条件

- READMEではPython 3.8以上を要求し、Windows・macOS・Linuxでソースから実行できるとしています。環境によってTkinterの追加導入が必要な場合があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得して仮想環境を作成し、`pip install -r requirements.txt`を実行した後、`python main.py`で起動します。READMEにはWindows向け実行ファイルをReleasesから取得して起動する方法も記載されています。

## 変更履歴

- 2026-12-26: 初回登録
