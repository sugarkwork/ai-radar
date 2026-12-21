---
name: "Hermes Skill Factory"
genre: "coding-agent"
url: "https://github.com/Romanescu11/hermes-skill-factory"
repo: "Romanescu11/hermes-skill-factory"
license: "unknown"
stars: 572
language: "Python"
created: "2026-03-18"
updated: "2026-03-18"
forks: 74
open_issues: 7
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 15
archived: false
flags: ["unverified"]
risk_notes: "READMEはHermes Agent v2026.3以降を要件としている。ライセンス欄はMITと記載されている一方、取得済みリポジトリ情報ではライセンス不明。実機での動作は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/GitTrend0x/status/2134861556026343537"]
fetched_at: "2026-12-21T05:46:26.198812+00:00"
---

# Hermes Skill Factory

## 出来ること

- READMEによると、Hermes Agentでの作業パターンを検出して再利用可能なスキルを提案し、SKILL.md、スラッシュコマンド用プラグイン、または両方を生成する。生成先は `~/.hermes/skills/<category>/<name>/SKILL.md` と `~/.hermes/plugins/<name>.py` と説明されている。

## 目的・背景

- 繰り返す作業手順をHermesの再利用可能なスキルにするためのメタスキルとして紹介されている。パターン検出や自動提案の効果はREADMEの説明であり、独立した実測ではない。

## 依存関係

- README記載の要件はHermes Agent v2026.3以降。その他の依存関係は取得済みREADMEに記載がない。

## 実行条件

- README記載の手順は、リポジトリをcloneして `bash install.sh` を実行する方法、またはSKILL.mdとプラグインを `~/.hermes/` 配下へ手動コピーする方法。その後 `hermes skills reload` と `hermes skills enable skill-factory` を実行する。動作確認は未実施。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手動導入例: `mkdir -p ~/.hermes/skills/meta/skill-factory` の後、`skills/skill-factory/SKILL.md` をそのディレクトリへコピーし、`plugins/skill_factory.py` を `~/.hermes/plugins/` へコピーする。続けて `hermes skills reload`、`hermes skills enable skill-factory` を実行する。

## 変更履歴

- 2026-12-21: 初回登録
