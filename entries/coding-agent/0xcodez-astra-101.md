---
name: "astra-101"
genre: "coding-agent"
url: "https://github.com/0xCodez/astra-101"
repo: "0xCodez/astra-101"
license: "MIT"
stars: 120
language: "Shell"
created: "2026-12-20"
updated: "2026-12-20"
forks: 7
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 4463
archived: false
flags: ["unverified"]
risk_notes: "トークン消費・実行コスト、速度、生産性への効果は独立検証されていない。READMEの要件記述ではprofilesはCodex 0.134.0以上、/goalと/persistentは0.178.0以上で、README上部のCodex 0.178+表示とは適用範囲が異なる。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Yarad_ai/status/2135026725461348455"]
fetched_at: "2026-12-21T17:40:19.404406+00:00"
---

# astra-101

## 出来ること

- READMEでは、Codex向けに15個のAgent Skills、5つのcustom agents、AGENTS.mdへの短いルールブロック、3つのCodex profile、46個のプロンプトと5つの/goalテンプレートを提供すると説明している。作者はこれらをGPT-6.3 Astraの活用や作業の速度・効率向上に役立つものとして紹介しているが、効果の独立測定は確認できていない。

## 目的・背景

- READMEは、古いモデル向けに書かれた長いAGENTS.mdや曖昧な依頼、Persistent modeの常時利用が問題になりうるとして、古いルールの整理、完了条件の明示、時間予算、作業の確認と途中の方向修正を軸にしたCodex向け設定をまとめている。

## 依存関係

- READMEの要件はCodex CLIまたはGPT-6.3 Astraを利用できるChatGPT desktop app。profilesにはCodex 0.134.0以上、/goal単体と/persistentにはCodex 0.178.0以上が必要と記載されている。

## 実行条件

- README掲載のmacOS/Linux/WSL/Git Bash手順は、リポジトリをcloneしてinstall.shを実行し、codex -p astraで起動する。install.shには--dry-runオプションがある。Codex pluginとして使う手順も掲載されている。READMEは通常のインストール経路とplugin経路を両方使うとskillが重複表示されると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone https://github.com/0xCodez/astra-101`、`cd astra-101`、`bash install.sh --dry-run`で変更予定を確認し、`bash install.sh`を実行、`codex -p astra`で起動する。Codexへ貼り付けるインストール用プロンプトもREADMEに掲載されている。

## 変更履歴

- 2026-12-22: 初回登録
