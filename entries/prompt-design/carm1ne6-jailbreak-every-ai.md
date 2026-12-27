---
name: "jailbreak-every-ai"
genre: "prompt-design"
url: "https://github.com/Carm1ne6/jailbreak-every-ai"
repo: "Carm1ne6/jailbreak-every-ai"
license: "MIT"
stars: 274
language: "PowerShell"
created: "2026-12-11"
updated: "2026-12-21"
forks: 48
open_issues: 2
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 852
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はGPT-6.3 Astraと述べるが、READMEはAstraプロンプトの対象をGPT-6.2 Astraと記載している。 The source post names GPT-6.3 Astra, while the repository README identifies its Astra prompt as GPT-6.2. The README describes the prompts and test procedure, but does not independently establish that they reduce refusals or improve answer quality. Treat those effects as unverified."
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/NFT_Chen/status/2132095020895502510"]
fetched_at: "2026-12-26T23:51:00.593232+00:00"
---

# jailbreak-every-ai

## 出来ること

- READMEによると、Claude Code、Codex、Antigravity向けにモデル別のプロンプトを設定ファイルへ追加し、ChatGPTやclaude.aiなど向けのプロンプトをクリップボードへコピーできます。`jailbreak status`で設定状況を表示し、`jailbreak off`でプロンプトを取り除く手順も記載されています。

## 目的・背景

- READMEは、常設の指示欄やファイルにモデル向けプロンプトを置くツールとして説明しています。プロンプトによる拒否や回答品質への効果はREADME上の説明であり、独立した検証結果としては確認できていません。

## 依存関係

- READMEにはmacOS・Linux用のシェルインストーラーとWindows用PowerShellインストーラーが記載されています。`jailbreak test`は各エージェントのCLIと利用者自身のログインを使うと説明されています。その他の依存関係は、提供されたREADME本文からは確認できません。

## 実行条件

- READMEではWindows、macOS、Linuxを対象として挙げ、Claude Code、Codex、Antigravity/Gemini CLIを検出対象として説明しています。プロンプトを読み込ませるにはエージェントの新しいセッションを開始する手順です。投稿のGPT-6.3 Astraという記載に対し、READMEのAstraはGPT-6.2 Astraです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順では、macOS/Linuxは `curl -fsSL https://raw.githubusercontent.com/Carm1ne6/jailbreak-every-ai/main/install.sh | bash`、Windowsは `irm https://raw.githubusercontent.com/Carm1ne6/jailbreak-every-ai/main/install.ps1 | iex` でインストールします。対話コマンドは検出結果を表示してから変更の確認を求めるとREADMEにあります。インストールせず使う場合は、`prompts/`内のテキストを開いて対象アプリの指示欄へ貼り付ける方法も記載されています。

## 変更履歴

- 2026-12-27: 初回登録
