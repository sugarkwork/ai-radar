---
name: "Code Animation Prompts"
genre: "prompt-design"
url: "https://github.com/XiaoyeCodes/code-animation-prompts"
repo: "XiaoyeCodes/code-animation-prompts"
license: "unknown"
stars: 2233
language: "HTML"
created: "2026-10-29"
updated: "2026-11-05"
forks: 398
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 125376
archived: false
flags: ["unverified"]
risk_notes: "READMEは無料利用・共有を案内していますが、第三者コンテンツには個別ライセンスが適用されるとしています。添付READMEにはLICENSE.mdの本文がなく、個々の素材の利用条件とリポジトリ全体のライセンスは確認できません。実用性・再現性は未確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/CY160909/status/2130526804960272433"]
fetched_at: "2026-12-28T19:29:57.979220+00:00"
---

# Code Animation Prompts

## 出来ること

- READMEによると、341種のMarkdownスタイル提示と196枚の参考静止画を閲覧でき、付属の検索スクリプトやオフラインのスタイル選択器で候補を探せます。Claude Code／Codex向けSkillとして導入し、スタイルを参照しながらコードアニメーションを作る用途が説明されています。付属レンダラーは時間インターフェースを実装したHTMLをMP4へ書き出し、既存音声を混ぜられるとREADMEに記載されています。

## 目的・背景

- READMEは、スタイル提示や参照画像を手掛かりに、プログラミング助手でコードアニメーションを制作するための素材集・ツールとして紹介しています。作者は、提示される視覚方向と実際のアニメーション結果は内容、実装、レンダリングに依存すると説明しています。

## 依存関係

- スタイルの検索・閲覧にはレンダリング依存関係は不要とREADMEに記載されています。付属HTML→MP4レンダラーの利用にはPlaywright、Chromium、FFmpegが必要です。

## 実行条件

- README記載の手動インストール手順はGitとPython 3.10以上を前提とし、インストールスクリプトはファイルをコピーすると説明されています。SkillはCodexまたはClaude Codeの所定ディレクトリに導入します。HTMLからの書き出しはページがwindow.renderAt(t)を提供し、?export=1でリアルタイムループを停止することが条件です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneしてディレクトリへ移動し、Codexなら`python scripts/install_skill.py --target codex`、Claude Codeなら`python scripts/install_skill.py --target claude`を実行します。両方に導入する場合は`--target both`を指定します。HTMLを書き出す場合はPlaywrightとChromiumを用意し、FFmpegを確認したうえで、時間インターフェースに対応したHTMLを`skills/code-animation-prompts/scripts/render_video.py`へ渡します。

## 変更履歴

- 2026-12-28: 初回登録
