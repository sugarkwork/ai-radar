---
name: "师门笔法（advisor-writing）"
genre: "coding-agent"
url: "https://github.com/guojinchuan22-glitch/advisor-writing"
repo: "guojinchuan22-glitch/advisor-writing"
license: "unknown"
stars: 87
language: "Python"
created: "2026-12-20"
updated: "2026-12-20"
forks: 2
open_issues: 0
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 13
size_kb: 93
archived: false
flags: ["unverified"]
risk_notes: "READMEに開源许可证の記載がなく、ライセンスは確認できません。紹介されている効果・手順はREADMEの説明に基づくもので、実用性や再現性は未確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135193567333429717"]
fetched_at: "2026-12-22T03:45:09.794558+00:00"
---

# 师门笔法（advisor-writing）

## 出来ること

- READMEでは、导师または课题组の中国語論文を参照して初稿を改稿し、修訂全文、主要な変更点の対照、次回以降に使える「中文写法档案」を作る手順を説明しています。記載された利用範囲は、与えられた論文に見える書面表現の整理です。导师本人の執筆箇所や評価を特定・予測するものではないとREADMEは説明しています。

## 目的・背景

- 中国語論文の初稿を、导师または课题组の過去の同類論文で見られる表現や構成に照らして見直すためのSkillです。READMEの例では、欠測情報と標本数を対応する結果の近くに置き、観測記録にない有意差の主張を削る改稿を示しています。

## 依存関係

- READMEは、WorkBuddyでの利用と、Skillに対応する他の助手から advisor-writing/SKILL.md を使う方法を案内しています。ローカルツールとしてPythonで実行する検査スクリプトにも触れていますが、Skill利用全般の依存パッケージ一覧はREADMEに記載されていません。

## 実行条件

- 初回利用はWorkBuddyの新規タスクにリポジトリ取得を依頼する方法、またはZIPをWorkBuddyの技能画面から追加する方法が記載されています。他のSkill対応助手では advisor-writing フォルダーまたは SKILL.md を使うとしています。READMEは、原稿・注釈・出典表・写法档案を許可された私的環境に置くこと、助手のネット接続は利用サービスによること、スキャンや欄ずれ、版未確認の資料は原本で照合することを案内しています。

対応言語: 中国語の学術論文を入力資料とする用途がREADMEに記載されています。出力文の対応言語範囲は明記されていません。（出典: https://github.com/guojinchuan22-glitch/advisor-writing）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 导师または课题组の同類の中国語論文を8～15本選ぶ。PDF・Wordを指定するか、Zoteroで対象項目を選び「导出条目」から Zotero RDF と「导出文件」を選択して出力フォルダーを助手に伝える。題目情報だけのRIS、BibTeX、RDFでは本文を参照できないとREADMEにあります。
2. 初稿を渡し、必要に応じて原始記録・図表・引用原文も指定する。
3. 「用师门笔法参考这组中文论文改我的初稿，保留事实和引用，先给修订全文，再把写法存下来。」と依頼する。
4. 次回は写法档案と新稿を渡して「沿用上次的写法档案改这篇」と依頼する。READMEは、事実を原資料で確認するよう案内しています。

## 変更履歴

- 2026-12-22: 初回登録
