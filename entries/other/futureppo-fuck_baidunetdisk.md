---
name: "fuck_baidunetdisk"
genre: "other"
url: "https://github.com/Futureppo/fuck_baidunetdisk"
repo: "Futureppo/fuck_baidunetdisk"
license: "unknown"
stars: 1970
language: "Go"
created: "2026-11-30"
updated: "2026-12-06"
forks: 421
open_issues: 7
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 17
size_kb: 214
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、利用が百度網盤の規約に抵触し、機能制限やアカウント停止につながる可能性がある。作者はWindows実機でテスト済みと記載する一方、macOS/Linuxはクロスコンパイルと静的確認のみで実機未検証。READMEのライセンスバッジはPolyForm Noncommercial 1.0.0を示すが、添付README本文だけではライセンス条項を確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/bkdgiffug/status/2137776374622650425"]
fetched_at: "2027-01-01T03:49:31.212032+00:00"
---

# fuck_baidunetdisk

## 出来ること

- READMEは、百度網盤クライアントの高速ダウンロード用チケットと利用時間を延長するツールと説明している。ローカルプロキシ経由で特定のHTTPSリクエストを書き換える方式。READMEでは1回のチケット利用を約300秒以内にすることを推奨している。

## 目的・背景

- READMEによると、通常は1枚の高速化チケットが約5分で遅くなるため、新しいチケットを使って継続する。非公式の個人プロジェクトであり、商用利用や再販売などを目的としないよう記載されている。

## 依存関係

- ソースからビルドする場合はGo 1.26以上。macOS/Linuxではsudo権限が必要で、80・443番ポートが空いている必要がある。

## 実行条件

- Windows 10/11（x64・x86・ARM64）、macOS（Intel・Apple Silicon）、Linux（x64・ARM64）を対象としてREADMEに記載。macOS/LinuxではBaidu Netdiskクライアントの配置場所にも要件がある。Windowsは現ユーザー権限でクライアントプロキシを設定し、macOS/Linuxは/etc/hostsとローカル80・443番ポートを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、GitHub ReleasesからOS向けバイナリを取得し、クライアントをインストールしてサインインした状態で起動する。Windowsでは初回にローカルCA証明書の信頼を確認し、クライアントの高速化画面でチケットを使う。macOS/Linuxでは起動後にクライアントのプロキシを「No proxy」に設定する。利用後はEnterまたはCtrl+Cで設定を復元する。詳細な権限・復元・アンインストール手順はREADMEを参照。

## 変更履歴

- 2027-01-01: 初回登録
