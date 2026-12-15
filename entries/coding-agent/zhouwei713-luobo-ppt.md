---
name: "萝卜 PPT"
genre: "coding-agent"
url: "https://github.com/zhouwei713/luobo-ppt"
repo: "zhouwei713/luobo-ppt"
license: "MIT"
stars: 559
language: "Python"
created: "2026-10-08"
updated: "2026-10-22"
forks: 101
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 32
size_kb: 10916
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・効果は作者の説明であり、独立した実用性・再現性は未確認。日本語の入出力対応はREADMEから確認できない。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/fhwofjow51260/status/2121587964451213715"]
fetched_at: "2026-12-15T08:49:59.147235+00:00"
---

# 萝卜 PPT

## 出来ること

- 作者のREADMEによると、文章・題目・大綱からPPTを生成したり、既存のPPTを参考画像に合わせて美化したり、会社の.pptx/.potxテンプレート上に出稿したりできるAgent Skill。出力は編集可能な.pptxで、テキスト、表、PowerPointネイティブのグラフとして組み立てると説明されている。美化では原文の保持を逐頁で確認し、文字欠落やはみ出しなどを自動検査するという。内蔵スタイルは14種類。これらはREADMEに記載された作者の機能説明で、独立した実測結果ではない。

## 目的・背景

- 作者は、AI生成PPTで起きやすい編集しにくさ、内容の欠落、文字の縮小、ページ間のデザイン不統一などを減らすことを目的として説明している。スクリプトで検査可能なレイアウト規則を設け、Agentが内容理解やデザイン判断を担う構成としている。

## 依存関係

- README記載の必須依存はPython 3.8以上、python-pptx、Pillow、numpy、lxml、中国語フォント。推奨依存はLibreOffice、pdftoppmまたはPyMuPDF、画像生成API呼び出し用のrequests。画像生成モデル設定は任意。READMEには `python3 scripts/setup_check.py --install` で不足分を確認・インストールする手順がある。

## 実行条件

- READMEはClaude Code、Codex、Gemini CLI、Cursorなど、コマンドを実行できるAgentへの導入方法を記載している。Codexなどではリポジトリを `~/.agents/skills/luobo-ppt` にクローンする例がある。Windows向けにはinstall.batまたはPowerShellのinstall.ps1も案内されている。LibreOfficeがない場合は近似プレビューを使うとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入例（Codexなど）：
```bash
git clone https://github.com/zhouwei713/luobo-ppt.git ~/.agents/skills/luobo-ppt
```
導入後、新しいAgentセッションを開き、たとえば「この文章を12ページの口播PPTにして」と依頼する。READMEでは、初回利用時にSkillが環境を確認し、不足するPythonパッケージを補うとしている。

## 変更履歴

- 2026-12-15: 初回登録
