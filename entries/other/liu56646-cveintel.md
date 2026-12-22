---
name: "CVE 速览（CVEIntel）"
genre: "other"
url: "https://github.com/liu56646/CVEIntel"
repo: "liu56646/CVEIntel"
license: "Apache-2.0"
stars: 69
language: "Swift"
created: "2026-12-20"
updated: "2026-12-21"
forks: 2
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 610
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・手順・制約はリポジトリ作者の説明であり、この確認では実機の動作を独立検証していない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135268489330114676"]
fetched_at: "2026-12-22T08:40:38.279152+00:00"
---

# CVE 速览（CVEIntel）

## 出来ること

- CVE情報の閲覧、検索、收藏、タグ・メモ付きのローカル保存、CNAの検索・フォローに対応するiOSアプリ。CVE情報やリスク指標は公開データ源から取得し、保存した資料や設定は端末内に保持する。READMEによれば、閲覧・検索・ローカルフォローは遠隔通知サービスなしで利用できる。

## 目的・背景

- 作者は、アカウントなしで使えるiOS向け脆弱性情報アプリとして説明している。アプリには全CVEデータベース、脆弱性スキャナー、PoC実行機能は含まれない。オンライン検索では必要な番号や検索語が対応する公開データ源へ送信される。

## 依存関係

- iOSクライアントはSwiftUIとSwiftDataを使用し、READMEでは第三者iOSパッケージへの依存なしとされている。遠隔通知には別途Cloudflare Workerのデプロイが必要。Workerの実行・テストにはNode.js 22.19以上が必要とREADMEに記載されている。

## 実行条件

- MacでXcode 16以上を使い、CVEIntelプロジェクトを開いてCVEIntel SchemeとiOS 17以上のiPhoneシミュレーターを選び、⌘Rで起動する。Personal TeamでiPhoneへ入れる場合は、開発者モードを有効にしたペアリング済み端末を用意し、README記載の個人チーム用スクリプトを使う。この方法ではPush通知を受信できず、個人開発署名の有効期間は短いとREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- シミュレーターで試す場合は、MacでXcode 16以上から `ios/CVEIntel.xcodeproj` を開き、CVEIntel SchemeとiOS 17以上のiPhoneシミュレーターを選んで⌘Rを実行する。READMEの例では検索画面で `CVE-2024-3094` を検索し、詳細を開いてブックマーク、タグ、メモを追加する。個人チームで実機に導入する場合は `xcrun devicectl list devices` で端末を確認後、プロジェクトルートで `bash checks/personal.sh TEAM_ID DEVICE_ID BUNDLE_ID` を実行する。引数は自身の開発チームID、端末ID、一意のBundle IDに置き換える。個人チーム版では遠隔通知は使えない。

## 変更履歴

- 2026-12-22: 初回登録
