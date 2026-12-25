---
name: "郑希观点库 Skill"
genre: "finance-quant"
url: "https://github.com/lyra81604/zhengxi-views"
flags: ["unverified"]
risk_notes: "READMEのデータ網羅性、引用の正確性、スコアの妥当性、各AI環境での動作は独立検証していない。MITバッジがあるが、取得済みGitHubメタデータのライセンスはunknownで、適用条件は未確認。基金の評価は投資助言や将来の収益予測を保証しない。 GitHub APIでライセンスを確認できていません。"
repo: "lyra81604/zhengxi-views"
stars: 1797
forks: 197
open_issues: 0
size_kb: 5081
language: "Python"
created: "2026-06-20"
updated: "2026-10-12"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ruyi3699/status/2133392487729320296"]
fetched_at: "2026-12-25T07:35:41.598940+00:00"
---

# 郑希观点库 Skill

## 出来ること

- READMEによると、基金管理者の公開発言を原文の出典付きで検索し、見解の変化や投資方法を整理できる。基金の保有銘柄・実績と発言の比較、方法論に基づく推論、六次元のスコアカードも説明されている。推論は本人の発言と区別する。スコアは本人の投資傾向との類似度を表すという。

## 目的・背景

- 公開された定期報告、手記、取材記事を整理し、AIが基金管理者の見解を根拠付きで参照するためのSkill。READMEは2012～2026年の資料と8基金のスナップショット、全市場約2.7万基金の一覧を収録すると説明している。網羅性は著者の記述による。

## 依存関係

- コーパス検索は第三者ライブラリ不要とREADMEに記載されている。基金データの取得・スコアリングには requirements.txt による requests、beautifulsoup4、lxml の導入を案内している。

## 実行条件

- Claude Code向けにmacOS/LinuxとWindows PowerShellの手順がある。リアルタイム取得にはPython実行と外部ネットワーク接続が必要とされる。ファイルを読むだけの環境では収録資料を使う。WorkBuddyやCursor等の対応は著者の説明であり、各環境の設定に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeの場合、リポジトリの SKILL.md、README.md、references、scripts を ~/.claude/skills/zhengxi-views/ にコピーし、Claude Codeを再起動する。『郑希怎么看光通信』と質問して引用付き回答を確認する。基金データの取得が必要な場合はREADMEに従い pip install -r requirements.txt を実施する。

## 変更履歴

- 2026-12-25: 初回登録
