---
name: "muse-in-wechat"
genre: "other"
url: "https://github.com/wong2/muse-in-wechat"
repo: "wong2/muse-in-wechat"
license: "unknown"
stars: 13
language: "TypeScript"
created: "2026-10-21"
updated: "2026-12-25"
forks: 1
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 16
size_kb: 121
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスはGitHub API上でunknown。利用・再配布条件は確認できていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138305361358606712"]
fetched_at: "2027-01-01T00:17:41.216626+00:00"
---

# muse-in-wechat

## 出来ること

- 微信 Clawbot から Muse にテキストまたは画像を送り、Muse の返信を微信で受け取る。画像は説明文を添付できる。微信の1セッションに対応し、動画とファイルは非対応。Muse の承認待ち操作は微信で通知されるが、承認・拒否は Muse App で行う。

## 目的・背景

- READMEでは、公開サーバーを用意せずに微信 Clawbot から Muse と対話する用途として説明されている。

## 依存関係

- README記載の起動手順は Bun をインストールして `bun install`、`bun start`。微信連携に `weixin-agent-sdk` 0.7.0、Museの接続・認証管理に `muse-client` 0.5.0 を使用すると記載されている。初回のMuseペアリングにはmacOS、Bluetooth権限、Xcode Command Line Toolsが必要。

## 実行条件

- Museと微信のバインドが必要。初回MuseペアリングはmacOS上で行い、Muse SDK Tokenを取得してDeveloper modeから端末を追加する。ペアリング後の一般的な実行OS要件はREADMEに明記されていない。画像はJPEG、PNG、GIF、WebPで2 MiB以下なら直接送信し、それを超える画像や他形式はmacOSの`sips`でJPEG変換・圧縮を試みる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Bunをインストールする。2. リポジトリで `bun install` を実行する。3. `bun start` を実行し、案内に従ってMuseと微信をバインドする。初回MuseペアリングではSDK Tokenを用意し、Muse AppのSettings > DevicesでDeveloper modeを有効にしてAdd Deviceを選ぶ。微信は端末に表示されたQRコードを読み取ってバインドする。

## 変更履歴

- 2027-01-01: 初回登録
