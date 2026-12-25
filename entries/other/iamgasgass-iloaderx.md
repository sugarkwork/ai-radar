---
name: "iLoader X"
genre: "other"
url: "https://github.com/iamgasgass/iLoaderX"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は最新版を1.7.1としているが、取得済みREADMEの版は1.7.6。 投稿の最新版1.7.1に対し、取得済みREADMEは1.7.6。iOS 27以降の自己ペアリングにはsiboot X等の初期導入手段が必要。iOS 17.4〜26ではPCで作成したペアリングファイルを使用する。ライセンスはSideInstaller Licenseで、READMEはソース形式での共有とライセンス・クレジットの付記を条件としている。詳細な許諾範囲は未確認。 GitHub APIでライセンスを確認できていません。"
repo: "iamgasgass/iLoaderX"
stars: 350
forks: 26
open_issues: 2
size_kb: 25417
language: "Swift"
created: "2026-11-23"
updated: "2026-12-24"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/fhwofjow51260/status/2133547318347805073"]
fetched_at: "2026-12-25T03:10:18.539926+00:00"
---

# iLoader X

## 出来ること

- SideStore、LiveContainerなどのIPAの署名・インストール、証明書とプロビジョニングプロファイルの管理、App IDの残数表示、BariStoreの証明書・ペアリングファイルとの互換性を提供すると作者は説明している。

## 目的・背景

- SideInstaller 2.6.0を基にした非公式フォーク。FrizzleMとは提携していない。iOS 27以降ではsiboot Xを用いたPC不要の初期導入手順を案内している。

## 依存関係

- PC不要の推奨手順ではsiboot Xとa-Shellまたはa-Shell miniを使用する。LoopbackにはClash Mi、Clash Meta、WireGuardなどを案内している。

## 実行条件

- アプリはiOS 17.4以降。PC不要の導入にはiOS 27以降、Wi-Fi、デベロッパモード、Apple Account、Loopbackが必要。READMEによれば無料のApple Accountも利用可能。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- iOS 27以降でa-Shellまたはa-Shell miniを用意し、公式READMEのsiboot X導入手順に従って自己ペアリングとiLoader Xの署名・導入を行う。Loopbackを有効化し、Apple AccountでサインインしてInstallタブから対象アプリを導入する。公式配布元のみを利用するよう作者が注意している。

## 変更履歴

- 2026-12-25: 初回登録
