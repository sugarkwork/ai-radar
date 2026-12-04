---
name: "Éclair Skills"
genre: "coding-agent"
url: "https://github.com/Jacckisback/eclair-skills"
repo: "Jacckisback/eclair-skills"
license: "AGPL-3.0"
stars: 1
language: "Python"
created: "2026-11-08"
updated: "2026-11-10"
forks: 0
open_issues: 0
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 10
size_kb: 3074
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ThierryGustinAI/status/2119951180323319820"]
fetched_at: "2026-12-03T06:16:30.251411+00:00"
---

# Éclair Skills

## 出来ること

- Éclair CMS 2.0.x向けの200個のAgent Skillsを収録。エージェントがサイトや機能の開発時に参照する診断手順、手順、セキュリティ上の不変条件、受け入れ基準を提供する。Commerce、LMS、SEO、セキュリティなど18の分野を扱う。READMEでは、SkillsはPHP拡張そのものではなく、エージェント向けのガイドと説明されている。

## 目的・背景

- エージェントがÉclair CMSの契約や利用可能な機能を確認してから実装し、CMSコアを変更せず、サイトのテーマや拡張領域にコードを配置する開発を支援する。READMEは、未対応機能やコアの制約も各Skillで明示すると説明している。

## 依存関係

- Skillsライブラリの取得・検証・導入にはGitとPython 3（標準ライブラリのみ）が必要。READMEは、PHP例とテストの実行要件としてPHP 8.1以上を挙げている。

## 実行条件

- README記載の対象はÉclair CMS 2.0.x。Skillを使う際は、実際のCMSバージョン、eclair-extension/1マニフェスト、利用可能な機能を確認する手順が示されている。READMEは、ライブサイトにインストールするプラグインではないと説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得して `python3 scripts/validate_skills.py` で検証する。`python3 scripts/install_skills.py --list` で一覧を表示し、`python3 scripts/install_skills.py --project /path/to/my-site --category commerce` のようにカテゴリまたはSkillを指定して導入する。

## 変更履歴

- 2026-12-04: 初回登録
