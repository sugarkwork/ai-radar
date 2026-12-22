---
name: "wechat-cli"
genre: "other"
url: "https://github.com/chaenmasahiro0425/wechat-cli"
repo: "chaenmasahiro0425/wechat-cli"
stars: 1
forks: 1
open_issues: 0
size_kb: 47244
language: "Python"
created: "2026-12-18"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 24
commits_90d: 24
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/masahirochaen/status/2134543870155469035"]
fetched_at: "2026-12-21T07:39:47.917230+00:00"
---

# wechat-cli

## 出来ること

- Mac版WeChatで検索可能な履歴を横断し、会話名・日時・送信者・本文を一覧表示する。保存済み履歴、クリップボード、標準入力の検索にも対応。JSON出力や件数集計が可能。送信・引用返信はMacで選択中の会話を対象とする実験機能で、毎回内容確認と本人認証が必要。未同期・削除済み履歴の復元や画像・音声・添付内容の検索はできない。

## 目的・背景

- 覚えている言葉から過去の連絡を探し、別々の会話に届いた予定変更などを時系列で比較するための非公式CLI。WeChat・Tencentとの提携はない。分類はキーワードに基づく候補で、送信者名の文字認識には誤読の可能性がある。

## 依存関係

- デモにはPython 3.9以上とGitが必要。追加パッケージは不要とREADMEに記載されている。

## 実行条件

- 全チャット検索にはmacOS 14以降、ログイン済みMac版WeChatのチャット一覧、ターミナルの権限確認が必要。検索中はマウスやウィンドウを操作しない。Mac以外ではUTF-8テキストを標準入力から検索できる。検索語はWeChatに渡り、検索履歴やターミナル出力に内容が残ることがある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 架空の会話を使うデモはWeChatへのログイン不要。
```sh
git clone https://github.com/chaenmasahiro0425/wechat-cli.git
cd wechat-cli
python3 wechat-cli --demo --topic deadline -q 企画書
```
Macの全チャット検索では権限を確認し、次を実行してから検索語を入力する。
```sh
make
./wechat-cli --all-chats --messages --ask
```

## 変更履歴

- 2026-12-22: 初回登録
