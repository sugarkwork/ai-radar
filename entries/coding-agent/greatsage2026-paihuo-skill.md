---
name: "派活（paihuo-skill）"
genre: "coding-agent"
url: "https://github.com/GreatSage2026/paihuo-skill"
repo: "GreatSage2026/paihuo-skill"
license: "MIT"
stars: 2
language: "Python"
created: "2026-12-23"
updated: "2026-12-24"
forks: 0
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 40
archived: false
flags: ["unverified"]
risk_notes: "README記載の費用・所要時間・テスト結果は作者による少数回の試行報告で、独立実測ではない。DeepSeek、Kimi、智谱の実モデル接続はREADME上、本機の假接口でのみ確認され、真モデルでは未実行。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/KOF97AI/status/2136659830433784096"]
fetched_at: "2026-12-26T15:58:12.841183+00:00"
---

# 派活（paihuo-skill）

## 出来ること

- READMEによると、Claude CodeまたはCodexを総指揮役にして、設計と作業手順をタスク票にまとめ、別のモデルへ実装やコード調査を割り当て、最後に受け入れ確認を行う。担当モデルや作業の深さを設定でき、小規模な作業は総指揮役自身で行う判断も含む。

## 目的・背景

- READMEでは、最も高性能なモデルを設計と確認に使い、長い実装や広範なコード調査を別モデルへ割り当てることで、モデル間の手作業による切り替えを減らし、利用量を抑える狙いを説明している。費用や返工の数値は作者が少数回の試行で報告したもので、一般的な効果を示す独立検証ではない。

## 依存関係

- README記載の導入条件はmacOSまたはLinux、Python 3、gitのコミット履歴があるプロジェクト。総指揮役にClaude CodeまたはCodexを使い、作業モデルとしてログイン済みのcodex、ログイン済みのagy（Antigravity）、または自身で接続するモデルのいずれかを用意する。各モデルの追加条件はREADMEの説明に従う。

## 実行条件

- Codexのサンドボックスは既定でネットワーク接続できず、READMEではworker.pyの実行をサンドボックス外で許可する操作が必要と説明している。モデル事業者へ要件文とプロジェクトコードが送信されるため、機密プロジェクトでは送信可否の確認が必要。READMEによると、DeepSeek・Kimi・智谱の接続手順は本機の偽接口でのみ確認され、実モデルは未実行。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの表に従い、`paihuo`フォルダをClaude Codeなら`~/.claude/skills/`またはプロジェクト内`.claude/skills/`へ、Codexなら`~/.agents/skills/`またはプロジェクト内`.agents/skills/`へコピーする。
2. 総指揮役に「用派活做下面的需求」と依頼する。特定モデルへ割り当てる場合は「让 Gemini 先看看这个项目」などと指定する。
3. 担当モデルや得意分野を変更する場合は、README記載の`~/.config/paihuo/workers.json`を設定する。
4. Codex利用時は、派活実行のためサンドボックス外で`worker.py`を実行する許可が必要になる場合がある。

## 変更履歴

- 2026-12-26: 初回登録
