---
name: "LinkedIn skill for Muse"
genre: "agent-framework"
url: "https://github.com/GMAn0n/muse-linkedin-skill"
repo: "GMAn0n/muse-linkedin-skill"
license: "unknown"
stars: 4
language: "HTML"
created: "2026-10-08"
updated: "2026-10-08"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 6
size_kb: 56
archived: false
flags: ["unverified"]
risk_notes: "READMEにライセンス条件の記載を確認できず、リポジトリのライセンスも不明。機能説明はREADMEの記述に基づき、独立した動作確認はしていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/awe0_io/status/2136026094444933375"]
fetched_at: "2026-12-24T14:48:02.496776+00:00"
---

# LinkedIn skill for Muse

## 出来ること

- READMEでは、LinkedInプロフィール（名前、見出し、LinkedIn ID）の取得、テキスト投稿、最近の投稿一覧を機能として挙げている。投稿は毎回、投稿する正確な文章について利用者の明示承認を必要とする。最近の投稿一覧にはLinkedInの追加承認が必要と記載されている。

## 目的・背景

- MetaのMuseにLinkedIn連携機能を追加するskillとして説明されている。

## 依存関係

- 利用者自身のLinkedInアクセストークンが必要。プロフィール取得にはOpenID Connectの「openid profile email」、投稿には「w_member_social」のスコープが必要とREADMEに記載。投稿一覧の読み取りにはパートナー制限のある製品の承認が必要とされる。

## 実行条件

- READMEの手順では、リポジトリのlinkedin/フォルダをMuseワークスペースの~/workspace/skills/linkedin/にコピーし、MuseにLinkedIn connectorの設定を依頼する。トークンはチャットに貼らず、Museが提示するセキュアフォームに入力する手順が説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- LinkedIn Developer Portalで必要な製品とスコープを有効にしてアクセストークンを発行する。リポジトリのlinkedin/フォルダをMuseワークスペースへコピーし、Museに「set up a LinkedIn connector」と依頼して、提示されたフォームからトークンを登録する。

## 変更履歴

- 2026-12-24: 初回登録
