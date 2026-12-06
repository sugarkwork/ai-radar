---
name: "Research Loop Skills"
genre: "agent-framework"
url: "https://github.com/wrencanfly/research-loop-skills"
repo: "wrencanfly/research-loop-skills"
license: "MIT"
stars: 84
language: "Python"
created: "2026-11-08"
updated: "2026-11-08"
forks: 6
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 1068
archived: false
flags: ["unverified"]
risk_notes: "日本語を研究の入力・出力に使えるかは、添付READMEでは確認できない。READMEは読み込み動作がクライアントやモデル間で網羅的に試されていないこと、検査スクリプトは科学的真偽や情報源の信頼性を判定せず、予算上限も実行時に強制しないことを説明している。実用性・再現性は独立確認していない。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/lovethelife2333/status/2129431722433409169"]
fetched_at: "2026-12-06T20:36:16.902049+00:00"
---

# Research Loop Skills

## 出来ること

- 7つのポータブルなMarkdownスキルで、研究課題の設定、根拠と主張の対応付け、競合仮説と検証方法の設計、検索・計算・実験の実行、結論の確認、証拠と不確実性の統合を支援する。任意のPythonスクリプトは記録の構造や参照、終了条件を検査する。READMEは、科学的真偽や情報源の信頼性、文章の忠実性を判定するものではなく、実際の支出上限も強制しないと説明している。

## 目的・背景

- 研究の結論を、どの情報源が支えるか、何が反証になり得るか、いつ調査を終えるかを記録し、次の人が確認できる形にするための研究方法。READMEはAnthropicの研究に着想を得た一方、Research Loopのワークフローは独自の設計提案で、その研究により検証されたものではなく、Anthropicとの提携もないと説明している。

## 依存関係

- READMEによると、任意の構造化記録チェッカーはPython 3.9以上と標準ライブラリのみを使用する。スキルの読み込み動作はクライアントやモデル間で網羅的には検証されていない。

## 実行条件

- Claude Codeではリポジトリをcloneし、7つのスキルフォルダをユーザーの`~/.claude/skills/`またはプロジェクトの`.claude/skills/`へコピーして、`/research-loop`に研究課題を渡す手順がREADMEにある。ワークスペースにアクセスできる任意のエージェントでは、`skills/research-loop/SKILL.md`を読ませ、課題、反復上限、保存先などを指定する例を示している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeの場合、README記載の手順は次の通り。`git clone https://github.com/wrencanfly/research-loop-skills.git`、`mkdir -p ~/.claude/skills`、`cp -R research-loop-skills/skills/* ~/.claude/skills/`を実行し、`/research-loop Does the evidence support rolling out tool X to the whole team next quarter?`のように依頼する。ワークスペース対応エージェント向けには、`skills/research-loop/SKILL.md`を読み込ませ、研究課題と反復回数・停止条件・保存先を指定する例がある。

## 変更履歴

- 2026-12-06: 初回登録
