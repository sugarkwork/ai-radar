---
name: "微信公众号托管自动运营 Skill"
genre: "agent-framework"
url: "https://github.com/oaze-aigc/wechat-official-account-ops-skill"
repo: "oaze-aigc/wechat-official-account-ops-skill"
license: "MIT"
stars: 81
language: "unknown"
created: "2026-12-15"
updated: "2026-12-24"
forks: 9
open_issues: 0
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 14
size_kb: 4902
archived: false
flags: ["unverified"]
risk_notes: "Muse環境が必要で、Museなしでは自動運営できず手順書としての参照に限られる。機能・運用内容はREADMEに基づく記載で、独立した動作検証は未実施。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2136683925875376129"]
fetched_at: "2026-12-26T11:03:58.800796+00:00"
---

# 微信公众号托管自动运营 Skill

## 出来ること

- READMEによると、Muse環境でアカウントのログイン状態を引き継ぎ、热点選定、オリジナル記事の執筆、許諾済み実写写真の選定と出典表示、報紙風レイアウト、下書き保存、予約投稿を行う流れを提供する。投稿前には管理者のQR確認が必要とされる。作者はアカウント運用の自動化を説明しているが、各機能の独立した動作確認はしていない。

## 目的・背景

- 作者は、公众号の日々の運営に伴う热点調査、記事作成、画像選定、組版、投稿の作業を、Muse上の再利用可能なSkillとしてまとめたと説明している。

## 依存関係

- README記載の前提はMuse環境と、利用者自身の微信公众号および管理者によるQR認証。Museがログイン状態の引き継ぎと予約投稿を担い、Skillが記事制作から投稿準備までの手順を担う。

## 実行条件

- README記載の利用環境はMuse。初回のアカウント引き継ぎと投稿前に管理者のQR確認が必要。ログインが切れた場合は再認証が必要で、Muse環境がない場合は自動運営できず、手順の参考に限られる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: リポジトリを`~/workspace/custom-skills/wechat_official_account_ops`へコピーするか、Museにリポジトリを指定して同じ場所へ導入する。Museで「帮我托管微信公众号」と伝え、管理者QR認証後、アカウント確認、栏目設定、記事作成、画像選定、組版、下書き保存または予約投稿へ進む。投稿前の管理者QR確認は利用者が行う。

## 変更履歴

- 2026-12-26: 初回登録
