---
name: "whapa"
genre: "other"
url: "https://github.com/B16f00t/whapa"
repo: "B16f00t/whapa"
license: "unknown"
stars: 1713
language: "Python"
created: "2018-01-05"
updated: "2026-08-02"
forks: 361
open_issues: 68
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 31849
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはGitHub API上でunknown。利用・再配布条件は確認できていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ruyi3699/status/2119872148831715502"]
fetched_at: "2026-11-25T23:15:58.803425+00:00"
---

# whapa

> 出典の確認日時: 2026-11-25 23:15 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- WhatsAppのAndroid・iOSデータベースを解析し、暗号化バックアップの復号、Google Drive/iCloudバックアップの抽出、チャットのマージやエクスポート済みチャットの解析を行うツール群。検索条件を指定したレポート、印刷用レポート、CSVを出力でき、添付メディアをレポートにリンクまたはコピーできる。

## 目的・背景

- READMEによると、WhatsAppのデータベース形式変更後も現行・旧Androidスキーマを扱い、iOS対応やcrypt15復号、近年追加されたメッセージ種別に対応するバージョン2.00を公開。各ツールはCLIで単独利用でき、GUIからまとめて操作することもできる。

## 依存関係

- Python 3.11以降が必要。READMEでは全機能の依存関係はdoc/requirements.txtに記載し、CLIでGoogle Drive/iCloudを使わない場合の最小例としてpycryptodomeとcoloramaの導入を案内している。

## 実行条件

- READMEではLinux、Windows、macOSでテストしたと記載。暗号化DBの復号にはバックアップキーまたはroot keyが必要。画像・音声・動画などの添付はDB内に含まれず、端末等から別途コピーしてメディアフォルダを指定する。Google Drive/iCloud機能には追加依存関係が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.11以降を用意し、リポジトリをcloneしてdoc/requirements.txtをインストールする。暗号化バックアップの例は `python3 libs/whacipher.py -f msgstore.db.crypt15 -d key -o msgstore.db`。内容確認は `python3 libs/whapa.py msgstore.db -i 3`、レポート生成は `python3 libs/whapa.py msgstore.db -m -a -wa wa.db -r EN -o ./report`。READMEはiOSのChatStorage.sqliteにも同様のレポート手順を示している。

## 変更履歴

- 2026-12-05: 初回登録
