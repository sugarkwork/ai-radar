---
name: "WechatExporter"
genre: "other"
url: "https://github.com/BlueMatthew/WechatExporter"
flags: ["unverified"]
risk_notes: "READMEに記載された動作確認例はWeChat 6.3.30〜8.0.9などで、より新しいWeChat版への対応はREADMEから確認できません。Android端末の記録もiPad/iPhoneへ移行してiTunesバックアップを作成する手順です。"
repo: "BlueMatthew/WechatExporter"
stars: 8792
forks: 990
open_issues: 132
size_kb: 4690
language: "C++"
created: "2020-10-19"
updated: "2026-12-30"
archived: false
license: "GPL-2.0"
commits_30d: 3
commits_90d: 6
commit_cadence: "monthly"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/leaf_sanren/status/2138270129632735388"]
fetched_at: "2027-01-01T02:59:28.521765+00:00"
---

# WechatExporter

## 出来ること

- iTunesで作成した端末バックアップからWeChatの会話をText、HTML、PDF形式で出力します。出力ページの読み込み方式やフィルターを設定でき、増分エクスポートにも対応するとREADMEに記載されています。

## 目的・背景

- WeChatのチャット記録を端末バックアップから複数形式のページとして出力するツールです。READMEによると、元となったWechatExport-iOSをC++で実装し、複数プラットフォームで依存を少なくして動かすことや、グループ名・メッセージ形式への対応追加を目的としています。

## 依存関係

- 配布済み実行ファイルの利用に必要な依存関係は、READMEに網羅的な記載がありません。Windowsで必要なDLLが不足する場合はVisual C++ 2017再頒布可能パッケージをインストールするよう案内されています。ソースからのビルド依存としてlibxml2、libcurl、libsqlite3、libprotobuf、libjsoncpp、lame、silk、libplistなどが列挙されています。

## 実行条件

- README記載の実行環境はWindows 7以降（XP非対応、Visual C++ 2017 redist）とmacOS 10.10以降です。iTunesでパスワードを設定せずに端末バックアップを作成してから実行します。PDF出力はHTMLページをChromeまたはEdgeでPDF化する方式です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. iTunesでiPhone/iPadを、バックアップのパスワードを設定せずにバックアップします。
2. GitHub ReleasesからWindows x64版またはmacOS x64版の実行ファイルを取得して展開します。
3. WechatExport.exe（Windows）またはWechatExporter（macOS）を起動し、画面の案内に従って出力します。
4. 必要に応じてメニューの「オプション」でページ読み込み方式、フィルター、増分出力を設定します。

## 変更履歴

- 2027-01-01: 初回登録
