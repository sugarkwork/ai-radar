---
name: "ranotion"
genre: "other"
url: "https://github.com/nwnuyhs/ranotion"
repo: "nwnuyhs/ranotion"
license: "Apache-2.0"
stars: 1
language: "JavaScript"
created: "2026-12-19"
updated: "2026-12-19"
forks: 0
open_issues: 0
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 12
size_kb: 83
archived: false
flags: ["unverified"]
risk_notes: "READMEは、ワークスペースの同期リンクを持つ人は閲覧・編集できるため、機密情報を保存しないよう案内しています。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/fanfankp/status/2134289800588923037"]
fetched_at: "2026-12-21T19:39:13.203287+00:00"
---

# ranotion

## 出来ること

- テキスト、見出し、ToDo、リスト、トグル、引用、コードブロックなどを扱うブロックエディター、ページの階層化、検索、Markdownエクスポート、ダークモード、モバイルレイアウト、自動保存、オフライン時のローカルキャッシュをREADMEが説明しています。

## 目的・背景

- READMEでは、Rattleでバックエンドを書いたNotion風の個人用ノートアプリと説明されています。

## 依存関係

- フロントエンドはビルド手順不要のHTML/CSS/JavaScriptと記載。バックエンドはRattle製で、対応する標準ライブラリの`std::net`、`std::fs`、`std::thread`のみを使うゼロ依存HTTP/1.1サーバーと説明されています。rustcでもビルド可能とREADMEにあります。

## 実行条件

- README記載の実行例は`PORT=18790 DATA_DIR=./data PUBLIC_DIR=./public ./ranotion`です。環境変数の既定値はHOST=`0.0.0.0`、PORT=`18790`、DATA_DIR=`data`、PUBLIC_DIR=`public`。Rattleのプリビルドツールチェーンを使うビルド手順にはx86-64 LinuxとAVX2の条件が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのRattleビルド手順: `curl -fsSL https://raw.githubusercontent.com/mikamika06/rattleup/main/install.sh | sh`を実行し、`export PATH="$HOME/.rattle/bin:$PATH"`を設定してから`./scripts/build-rattle.sh`を実行。生成したバイナリは`PORT=18790 DATA_DIR=./data PUBLIC_DIR=./public ./ranotion`で起動できます。

## 変更履歴

- 2026-12-22: 初回登録
