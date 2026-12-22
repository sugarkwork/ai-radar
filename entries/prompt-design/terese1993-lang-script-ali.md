---
name: "阿狸剧本Skill"
genre: "prompt-design"
url: "https://github.com/terese1993-lang/script-ali"
flags: ["unverified"]
risk_notes: "ライセンスは不明。利用・再配布条件は確認できていない。 GitHub APIでライセンスを確認できていません。"
repo: "terese1993-lang/script-ali"
stars: 68
forks: 14
open_issues: 0
size_kb: 23
language: "Python"
created: "2026-12-19"
updated: "2026-12-19"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2134825789829062787"]
fetched_at: "2026-12-21T07:27:41.157578+00:00"
---

# 阿狸剧本Skill

## 出来ること

- 故事のアイデアや既存脚本から、演じられる分集脚本や逐鏡文字表を作成する。台詞を維持した分鏡化、指定場面のみの改稿、講評のみの依頼も可能とREADMEは説明する。逐鏡表には鏡号、場景、人物、動作描述、主画面描述、運鏡、台詞を含む。Excel出力と人物参考画像の追加にも対応するとされる。

## 目的・背景

- 短編制作の脚本と撮影用の逐鏡表を整理するためのローカルSkill。作者は人物間の受け答え、情報を知る順序、道具の受け渡しを確認する方針を示している。撮影時間は事前推定。出図は利用する助手の能力に依存する。

## 依存関係

- 文章作成は対話助手が担当し、表計算ツールや画像生成アカウントは必須ではない。付属ツールでExcelを出力する場合はPython 3.10+とopenpyxl 3.1が必要。人物画像を埋め込む場合はPillowも必要。

## 実行条件

- ローカルSkillをサポートするCodexを使用する。個人技能ディレクトリは ~/.codex/skills/。READMEによると出力ツールはローカルファイルのみを読み取る。OSの明示的な対応範囲はREADMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. CodexにGitHubの terese1993-lang/script-ali のルートからSkillを導入し、既存版を保持するよう依頼する。
2. 手動の場合はmain.zipを展開し、SKILL.mdを含むフォルダをscript-aliと名付け、~/.codex/skills/に配置する。同名フォルダがあれば旧版を保存する。
3. セッションを開き直し、$script-ali に故事のアイデアを添える。例：先写一集，后面带上对应分镜。

## 変更履歴

- 2026-12-22: 初回登録
