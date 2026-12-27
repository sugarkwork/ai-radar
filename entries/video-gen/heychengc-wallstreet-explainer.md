---
name: "wallstreet-explainer"
genre: "video-gen"
url: "https://github.com/HeyChengC/wallstreet-explainer"
repo: "HeyChengC/wallstreet-explainer"
license: "unknown"
stars: 1616
language: "JavaScript"
created: "2026-10-18"
updated: "2026-12-12"
forks: 253
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 21
size_kb: 88222
archived: false
flags: ["unverified"]
risk_notes: "投稿者は素材検索、証拠画面の切り抜き、音声生成、編集、人物切り抜き、図表等の自動化を述べている。READMEにも対応機能の説明はあるが、成果の品質や再現性は独立確認していない。READMEによればニュース画面等はコメント・解説用途で出典を記載する想定。第三者素材の権利条件は個別確認が必要。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/fhwofjow51260/status/2124478686963601850"]
fetched_at: "2026-12-27T01:27:07.959587+00:00"
---

# wallstreet-explainer

## 出来ること

- READMEでは、選題または口播動画を入力して財経・テクノロジー解説動画を作るワークフローとして説明されている。横16:9・縦9:16、口播あり・なしの4モードを掲載。素材検索、ニュースページの画面取得、重要箇所の強調、数字や金額の図表化、音声付与、動画出力などを説明している。これらはREADME記載の機能説明であり、出力品質や再現性は独立確認していない。

## 目的・背景

- 財経・テクノロジーの解説動画制作を、選題または口播動画から進めるAI向けスキルとしてREADMEに記載。ニュース原文、実写素材、データ図表を組み合わせる想定。

## 依存関係

- READMEの手動導入手順ではPython 3.10以降、Node.js 18以降、PATHに設定したffmpeg、requirements.txtのPython依存、npm依存、Playwright Chromiumが必要。フォントはMiSans、阿里妈妈数黑体、Bebas Neue、Montserrat、Noto Sans SCを別途用意してfonts/に配置するよう記載。人物切り抜き時のエラーにはonnxruntime-gpuまたはonnxruntime、逐字アラインメントにはfaster-whisperまたはローカルモデル設定を案内している。

## 実行条件

- READMEの例はClaude Codeへの導入と利用。冒頭ではClaude Code・Codex対応と記載している。手動導入例はClaude Code向けで、Python 3.10以降、Node.js 18以降、ffmpeg、Playwright Chromium、指定フォントを要する。OSの対応範囲はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手動導入例：`git clone https://github.com/HeyChengC/wallstreet-explainer.git ~/.claude/skills/wallstreet-explainer`、作成したディレクトリへ移動し、`pip install -r requirements.txt`、`npm install && npx playwright install chromium`を実行。フォントをfonts/へ置いた後、Claude Codeを再起動し、例として「用 wallstreet-explainer 做一条 1 分钟的片子，讲 AI 到底有多烧钱」と依頼する。口播動画があれば一緒に渡す。

## 変更履歴

- 2026-12-27: 初回登録
