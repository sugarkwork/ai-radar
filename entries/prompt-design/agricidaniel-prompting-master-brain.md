---
name: "Prompting Master Brain"
genre: "prompt-design"
url: "https://github.com/AgriciDaniel/prompting-master-brain"
repo: "AgriciDaniel/prompting-master-brain"
license: "MIT"
stars: 150
language: "Python"
created: "2026-12-10"
updated: "2026-12-10"
forks: 11
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 1492
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Ryrenz/status/2134228514756759700"]
fetched_at: "2026-12-21T23:52:01.613679+00:00"
---

# Prompting Master Brain

## 出来ること

- READMEでは、Anthropic・Google・OpenAIの公式プロンプトガイド等をもとにした比較表、プロンプトパターン集、モデル間の移行チェックリスト、デバッグ例、評価ルーブリックを収録すると説明しています。資料を自分で読むか、フォルダをAIエージェントに読ませてプロンプトに関する質問へ出典付きで回答させる使い方が示されています。これらはREADME上の配布者による説明です。

## 目的・背景

- READMEは、モデルごとの推奨事項に沿ったプロンプト作成、モデル間のプロンプト移行、問題のあるプロンプトの修正、評価を支援する知識ベースとして紹介しています。根拠が見つからない項目は推測せず「gap」と記す方針も説明されています。

## 依存関係

- READMEにはObsidian vaultとしての利用と、Claude Code・Codex・Gemini CLI等のエージェントから資料を読む方法が記載されています。詳細な依存パッケージや全実行環境の要件は、確認できたREADME範囲では不明です。

## 実行条件

- 資料を読むだけなら、READMEの案内ではGitHub上のMarkdownを開けばよく、コーディングは不要です。Obsidianで使う場合はリポジトリを取得・展開して `assets/template-brain` をvaultとして開きます。エージェント連携にはREADME記載のClaude Codeプラグイン手順、または `install.sh` を使う手順があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 資料を読むだけなら、GitHub上でREADMEの「What's inside」にあるガイドを開きます。Obsidianで使う場合は、リポジトリをZIPで取得して展開し、Obsidianの「Open folder as vault」で `assets/template-brain` を選びます。エージェントへ導入する場合のREADME記載例は `git clone https://github.com/AgriciDaniel/prompting-master-brain.git`、`cd prompting-master-brain`、`./install.sh --target claude`（対象は `codex`、`gemini`、`all` に変更可）です。

## 変更履歴

- 2026-12-22: 初回登録
