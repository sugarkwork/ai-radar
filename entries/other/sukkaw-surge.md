---
name: "Sukka Ruleset"
genre: "other"
url: "https://github.com/SukkaW/Surge"
repo: "SukkaW/Surge"
license: "AGPL-3.0"
stars: 4846
language: "TypeScript"
created: "2020-12-21"
updated: "2026-12-24"
forks: 341
open_issues: 4
commits_30d: 47
commit_cadence: "daily"
commits_90d: 100
size_kb: 7634
archived: false
flags: ["unverified"]
risk_notes: "READMEは、一部の公共プロキシサービスでは第三者ルールの利用によりSLAやサポートが失われる場合があるとして、各サービスの規約確認を求めています。また、List/ip/china_ip.confのみCC BY-SA 2.0で、その他はAGPL-3.0と記載されています。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/bkdgiffug/status/2123663128520958126"]
fetched_at: "2026-12-25T16:41:02.194539+00:00"
---

# Sukka Ruleset

## 出来ること

- Surge、Mihomo、Clash Premium、sing-box、Surfboard for Android、Stash向けのルールセットを提供。READMEには広告・プライバシー保護・マルウェア・フィッシング対策、速度測定、CDN、ストリーミングサービスなどのルール例があります。作者は広告ブロック用ルールについて、ブラウザー拡張の代替にはならないと記載しています。

## 目的・背景

- 作者が収集・整理・保守する個人用ルールセット集です。READMEでは、ルールをdomainset、non_ip、ipの順に設定し、ドメイン系ルールをIP系ルールより前に置くよう説明しています。作者はこの順序で、プロキシ対象ドメインへのDNS問い合わせを避け、DNS汚染への保護を一定程度得られると説明しています。

## 依存関係

- 利用には対象となるルール形式を扱えるクライアントが必要です。READMEはSurge、Mihomo、Clash Premium、sing-box、Surfboard for Android、Stashを対象として記載しています。

## 実行条件

- READMEには、対応クライアントごとのルール形式と設定例があります。ルールセットを設定ファイルに追加する際は、domainset、non_ip、ipの順に配置するよう案内されています。広告ブロック用ルールはSurge for Mac向けを推奨し、モバイルでは専用ツールの利用を勧めています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEから利用クライアントに対応するルールセットURLと設定例を選び、設定ファイルに追加します。domainsetとnon_ipのルール群を先に、ipのルール群を後に配置します。例では、ポリシー名に「[Replace with your policy]」とある箇所を利用者の設定に合わせる必要があります。

## 変更履歴

- 2026-12-25: 初回登録
