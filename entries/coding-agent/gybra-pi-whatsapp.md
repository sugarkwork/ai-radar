---
name: "pi-whatsapp"
genre: "coding-agent"
url: "https://github.com/Gybra/pi-whatsapp"
repo: "Gybra/pi-whatsapp"
license: "MIT"
stars: 2
language: "TypeScript"
created: "2026-10-09"
updated: "2026-12-09"
forks: 2
open_issues: 1
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 55
size_kb: 196
archived: false
flags: ["unverified"]
risk_notes: "READMEは非公式WhatsApp連携の利用によりアカウント制限を受ける可能性を記載しています。Windowsは実験的で、エンドツーエンド未テストです。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2130920617876562180"]
fetched_at: "2026-12-28T05:23:44.362487+00:00"
---

# pi-whatsapp

## 出来ること

- PiからWhatsAppの会話を読み取り・検索できます。メッセージ、ファイル、音声の送信は、送信先と内容をPi上で確認して個別に承認した後に行われます。受信ファイルはbridgeのdownloadsフォルダに保存され、Piから開けます。

## 目的・背景

- WhatsAppとPiをつなぐ非公式拡張です。READMEによると、送信承認はbridge側でも強制され、Piの対話ターミナルが使えないモードでは送信を拒否します。

## 依存関係

- whatsapp-mcp bridgeが必要です。セットアップ時にダウンロードするか、利用者がビルドしたbridgeのパスを指定できます。

## 実行条件

- macOS（Apple Silicon）とLinux（x86-64）は実アカウントでテスト済みとREADMEに記載されています。Windowsは開発対象ですが、エンドツーエンドでは未テストです。WhatsAppのリンクにはスマートフォンでQRコードを読み取る必要があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pi内で `pi install npm:pi-whatsapp` を実行し、続けて `/whatsapp-setup` を実行します。表示されたQRコードをWhatsAppの「リンク済みデバイス」から読み取り、bridgeの自動起動設定を選びます。その後、Piに会話の読み取りや送信を依頼します。送信前には内容の確認と承認が必要です。

## 変更履歴

- 2026-12-28: 初回登録
