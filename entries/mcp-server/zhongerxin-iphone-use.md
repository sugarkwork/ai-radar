---
name: "iPhone Use"
genre: "mcp-server"
url: "https://github.com/zhongerxin/iPhone-use"
flags: ["unverified"]
risk_notes: "READMEではリポジトリを非公開としており、GitHubアクセス権または取得済みソースが必要。Codex版は匿名利用統計を既定で送信すると説明されている。日本語入力の対応範囲はREADMEに明記されていない。"
repo: "zhongerxin/iPhone-use"
stars: 5224
forks: 515
open_issues: 50
size_kb: 44977
language: "Python"
created: "2026-10-06"
updated: "2026-10-22"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 69
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Chenfacai0/status/2135678299875545478"]
fetched_at: "2026-12-23T22:19:07.159638+00:00"
---

# iPhone Use

## 出来ること

- 作者の説明では、CodexなどからUSB接続した実機iPhoneのアプリ起動、画面・控件ツリーの取得、タップ、スクロール、文字入力を実行できる。サイドバーにライブ画面を表示し、画面から直接操作する機能もある。要素の特定に失敗した場合はスクリーンショットを返し、座標による操作を案内する。入力と送信は分離され、認証は本人が行う。

## 目的・背景

- WebDriverAgent（WDA）を利用し、自然言語で指示した作業を実機iPhone上で実行するためのローカルMCPサービス、導入用スキル、画面表示widgetを提供する。作者は接続・ビルドの再利用や操作の一括処理で重複作業を減らすと説明している。

## 依存関係

- macOS、初期設定済みの完全版Xcode、署名に使用できるAppleアカウントと開発チーム、USB接続の実機iPhone、Python 3.9以降、Node.js 20.19以降・22.12以降・24以降の対応系列、npm 10以降。Codex版のインストールにはCodex CLIが必要。WDA 16.14.0の固定コミットを使用し、USB通信にはappium-ios-deviceを利用する。Appium Serverの別起動は不要とされる。

## 実行条件

- Xcodeが対象iOSをサポートしている必要がある。iPhoneでMacを信頼し、必要な開発者モードを有効化して、インストール・起動中はロックを解除する。本人の開発チームでWDA Runnerを署名し、端末上で起動する。READMEによれば脱獄は不要。操作開始前にpua_readyのready=trueを確認する。ライセンスはREADME上MIT。

対応言語: 文字入力では中国語とUnicode文字列の入力をREADMEが明記。その他の自然言語ごとの対応範囲は不明。（出典: https://github.com/zhongerxin/iPhone-use）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- アクセス権のあるソースを用意し、READMEのCodex向け手順に従ってリポジトリを取得する。
```sh
git clone https://github.com/zhongerxin/iPhone-use.git
cd iPhone-use
sh scripts/install.sh
```
インストール後にCodexを再接続するか新しいチャットを開く。iphone-use-setupにUSB接続した自分のiPhoneの設定を依頼する。既存のWDAを優先して再利用し、初回は自分のApple開発チームで署名・ビルド・起動する。必要な信頼設定や解錠は本人が行う。pua_setup(action="status")で既存作業を確認し、pua_readyがready=trueを返してから画面を表示する。匿名統計を無効にする場合はIPHONE_USE_ANALYTICS=0またはDO_NOT_TRACK=1を設定してMCPサービスを再起動する。

## 変更履歴

- 2026-12-23: 初回登録
