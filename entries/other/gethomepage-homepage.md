---
name: "Homepage"
genre: "other"
url: "https://github.com/gethomepage/homepage"
repo: "gethomepage/homepage"
stars: 34217
forks: 2193
open_issues: 1
size_kb: 58700
language: "JavaScript"
created: "2022-08-24"
updated: "2026-12-25"
archived: false
license: "GPL-3.0"
commits_30d: 52
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136138079618408911"]
fetched_at: "2026-12-25T05:20:22.512081+00:00"
---

# Homepage

## 出来ること

- READMEによると、サービスへのリンク、検索、天気や時刻などのウィジェットをまとめられる。Dockerコンテナの状態・統計表示とラベルによるサービス自動検出に対応する。テーマ、CSS・JavaScript、レイアウトを設定できる。

## 目的・背景

- 自分で運用するサービスへのアクセスと情報表示を一か所に集約する。設定にはYAMLまたはDockerラベルを使用する。

## 依存関係

- Dockerでの導入例がある。ソースからの構築にはpnpmを使用する。READMEではNext.jsアプリケーションと説明されている。Docker連携ではDockerソケットを任意でマウントする。

## 実行条件

- READMEではAMD64・ARM64向けイメージを案内している。Docker起動例では設定ディレクトリとHOMEPAGE_ALLOWED_HOSTSを指定する。信頼できないネットワークから到達可能にする場合、認証・TLS・Hostヘッダーの厳格な検証を行うリバースプロキシまたはVPNの背後に配置するよう求めている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカルの設定ディレクトリを作成し、ghcr.io/gethomepage/homepage:latestを使用する。HOMEPAGE_ALLOWED_HOSTSにアクセス先ホスト名を設定し、設定ディレクトリを/app/configへマウントしてポート3000を公開する。ソースから構築する場合はリポジトリを取得し、pnpm install、pnpm buildを実行する。初回はsrc/skeletonをconfig/へコピーし、HOMEPAGE_ALLOWED_HOSTSを指定してpnpm startを実行する。

## 変更履歴

- 2026-12-25: 初回登録
