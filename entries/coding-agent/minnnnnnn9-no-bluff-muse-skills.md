---
name: "NoBluff — skills that stop Muse from bluffing"
genre: "coding-agent"
url: "https://github.com/MINNNNNNN9/no-bluff-muse-skills"
repo: "MINNNNNNN9/no-bluff-muse-skills"
license: "MIT"
stars: 8
language: "Python"
created: "2026-12-11"
updated: "2026-12-31"
forks: 3
open_issues: 0
commits_30d: 66
commit_cadence: "daily"
commits_90d: 66
size_kb: 359
archived: false
flags: ["unverified"]
risk_notes: "README記載の評価では、通常条件の試行でスキル有無による正確性の差は測定されていない。検証手順やスキルの独立した実用効果は未確認。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138892988046873027"]
fetched_at: "2027-01-01T12:13:26.105761+00:00"
---

# NoBluff — skills that stop Muse from bluffing

## 出来ること

- Muse向けのスキル群。完了報告前に主張を示し、バグを修正前に再現し、checkerで検証する `proof_of_work`、再現可能な証拠を求める `evidence_code_review`、競合する仮説を検証して原因を調べる `root_cause_debugging`、変更前後のテスト比較を行う `safe_refactor`、ファイル上の根拠を示してコードベースを案内する `repo_onboarding` を収録。READMEは、検証不足の場合に未確認範囲を報告する方針も説明している。

## 目的・背景

- AIエージェントの完了報告に、実行されていないテストや作成されていないファイルが含まれる問題に対し、形容的な報告を証拠に置き換えることを目的としている。README記載の評価では通常条件で測定可能な正確性の差はなく、README自身もベンチマーク上の勝利を主張していない。

## 依存関係

- READMEにはPython 3を使うcheckerとインストーラの例がある。個々のスキル全体に必要な依存関係はREADMEだけでは確認できない。

## 実行条件

- READMEのインストール手順はGitでリポジトリを取得し、`python3 tools/install.py` を実行して `~/workspace/custom-skills` に配置する方法を示す。インストール後はMuseの新しい会話を開始してスキル一覧を更新する。対象OSやMuseの利用条件の詳細はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの例: `git clone https://github.com/MINNNNNNN9/no-bluff-muse-skills.git`、`cd no-bluff-muse-skills`、`python3 tools/install.py`。完了検証の例は `python3 skills/proof_of_work/scripts/verify.py /path/to/project --claim new_file.py`。checkerは検出したテストコマンドを実行し、git diffの要約、追加行の秘密情報・デバッグ残骸・新規TODOの検査、指定ファイルの存在確認を行うと説明されている。exit code 0をVERIFIED、1をFAILED、証拠不足をPARTIALLY VERIFIEDまたはINCONCLUSIVE（exit 2）として扱い、READMEではVERIFIEDのみが完了報告を支えるとしている。

## 変更履歴

- 2027-01-01: 初回登録
