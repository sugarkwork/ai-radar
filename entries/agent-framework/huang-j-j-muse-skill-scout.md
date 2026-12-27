---
name: "muse-skill-scout"
genre: "agent-framework"
url: "https://github.com/HUANG-J-J/muse-skill-scout"
repo: "HUANG-J-J/muse-skill-scout"
license: "MIT"
stars: 67
language: "Python"
created: "2026-12-10"
updated: "2026-12-11"
forks: 8
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 61
archived: false
flags: ["unverified"]
risk_notes: "cookie検索はXの自動化ルールに反し、アカウントがロックされる可能性があるとREADMEに記載。cookieはアカウントへの完全なアクセス権を持つため、使い捨てアカウントを使うよう案内されている。検索元によっては有料で、記載額は実行条件に依存する。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/iskunzhenbai/status/2136542745884021135"]
fetched_at: "2026-12-27T07:18:09.051196+00:00"
---

# muse-skill-scout

## 出来ること

- Xの検索元からMuse関連の投稿を集め、投稿の反応やリンク先を確認し、GitHub上のスキル候補を順位付けしたMarkdownまたはJSONレポートにまとめる。複数の検索元を併用して結果を統合・重複排除できる。SKILL.md等の危険な記述は候補から除外せず、警告として表示する。

## 目的・背景

- X上で共有されるMuse向けスキル推薦の中から、投稿の反応やGitHubリポジトリの情報をもとに候補を整理し、導入前に確認すべき記述も示すことを目的とする。READMEは、ツールがスキルを自動インストールせず、利用者が候補を判断すると説明している。

## 依存関係

- READMEはPython 3.8以上、標準ライブラリのみで動作すると記載。cookie検索を使う場合はPython 3.10以上とtwscrapeが必要。xkit、Grok CLI、X API、xAI APIは各検索元を使う場合の追加条件となる。

## 実行条件

- ローカル実行、cron、または別エージェントから利用できるとREADMEに記載。検索元により設定が異なり、cookie検索には使い捨てXアカウントのauth_tokenとct0、x-api検索にはX_BEARER_TOKEN、xai検索にはXAI_API_KEYが必要。投稿URLを直接指定する方法もある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Muse環境ではリポジトリURLをMuseに渡してスキルの導入を依頼する方法がREADMEに記載されている。手動の場合はREADME記載のファイルをMuseのcustom-skills配下へ配置する。単体実行では、利用する検索元を設定し、`python3 scout.py --hours 168`などで期間を指定して起動する。

## 変更履歴

- 2026-12-27: 初回登録
