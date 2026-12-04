---
name: "Phone Harness"
genre: "coding-agent"
url: "https://github.com/phone-harness/phone-harness"
repo: "phone-harness/phone-harness"
license: "MIT"
stars: 6333
language: "Python"
created: "2026-08-07"
updated: "2026-11-28"
forks: 670
open_issues: 115
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 68
size_kb: 1122
archived: false
flags: ["unverified"]
risk_notes: "READMEの取得内容がクラウド予約の説明途中で切れているため、料金・予約条件の詳細は確認できていない。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/GitTrend0x/status/2126473697674322144"]
fetched_at: "2026-11-28T22:37:34.113547+00:00"
---

# Phone Harness

## 出来ること

- Claude Code、Codexなどのエージェントから、iPhoneやAndroidを操作する。画面を読み、タップ・スクロール・文字入力などを行う。READMEによると、iPhoneはMacのiPhone Mirroring経由、Androidはadb経由で操作し、クラウド端末にも対応する。MCPサーバーも案内されている。

## 目的・背景

- エージェントが実際のスマートフォンを使い、アプリ操作を実行できるようにするツールとして紹介されている。READMEには、天気アプリを開く例や、配車を依頼するデモが掲載されている。

## 依存関係

- READMEのCLIセットアップ案内はPython 3.12とuvを指定している。Android端末はadbとUSBデバッグが必要。iPhoneはmacOS 15以降、iPhone MirroringとiOS 18以降のiPhone、アクセシビリティおよび画面収録の許可が必要とされる。

## 実行条件

- ローカルAndroidはmacOS、Linux、Windowsでadb経由、ローカルiPhoneはmacOSでiPhone Mirroring経由。クラウド端末にはPhone Harness Cloudのアカウントが必要とREADMEに記載されている。実際の利用には端末接続や必要なOS権限の設定が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のセットアッププロンプトを対応エージェントに渡す。案内ではuvとPython 3.12でCLIを導入し、`phone-harness skill`でスキルを登録後、`onboarding.md`に従って初期設定する。接続に失敗した場合は`install.md`を参照し、`phone-harness doctor`でセットアップを確認する。

## 変更履歴

- 2026-12-04: 初回登録
