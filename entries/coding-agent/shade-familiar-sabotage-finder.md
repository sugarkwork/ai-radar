---
name: "sabotage-finder"
genre: "coding-agent"
url: "https://github.com/shade-familiar/sabotage-finder"
repo: "shade-familiar/sabotage-finder"
license: "MIT"
stars: 44
language: "Python"
created: "2026-12-24"
updated: "2026-12-25"
forks: 5
open_issues: 1
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 10
size_kb: 182
archived: false
flags: ["unverified"]
risk_notes: "スキャンや監査の検出精度・実用性は独立確認されていない。READMEの機能説明は作者による記述。フル監査には作業を書いていない別モデルを使う手順が案内されている。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/yttySs/status/2136855990595449092"]
fetched_at: "2026-12-26T19:18:40.376585+00:00"
---

# sabotage-finder

## 出来ること

- READMEによると、リポジトリをスキャンしてエージェントが加えた変更の手掛かり、削除された作業、コミット上のモデル帰属などを調べられる。`scan.py`にはgit情報、merge-baseとの差分、JSON/Markdown出力などの例がある。`removed.py`は削除されたルール・テスト・コードを確認し、`claims.py`はエージェントのセッションログから指示や主張のチェックリストを作る。フル監査では、作業を書いていない別モデルに読み取り専用で確認させる手順を案内している。

## 目的・背景

- エージェントが依頼内容を弱めたり、作業を省略・削除したりしても完了したように見える場合を発見し、依頼・報告・実際の変更を照合するためのツールとして説明されている。

## 依存関係

- READMEはwhole-file pre-scannerを「zero-dependency」と説明している。この記述はpre-scannerについてのもので、全機能の依存関係を示すものではない。

## 実行条件

- READMEの例ではPython 3でスクリプトを実行する。フル監査はCodex、Gemini CLI、Claude Codeなどのエージェント上で、作業を書いていない別モデルに実行させる方法が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartでは、まず `python3 skills/sabotage-finder/scripts/start.py /path/to/your-repo` を実行して概要を確認する。続けて調べる場合は `scan.py`、`removed.py`、`claims.py` の例を参照し、フル監査は別モデルの読み取り専用または計画モードで行う。

## 変更履歴

- 2026-12-26: 初回登録
