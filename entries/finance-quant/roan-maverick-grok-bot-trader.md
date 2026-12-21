---
name: "Grok-Bot-Trader"
genre: "finance-quant"
url: "https://github.com/roan-maverick/Grok-Bot-Trader"
repo: "roan-maverick/Grok-Bot-Trader"
license: "MIT"
stars: 217
language: "Python"
created: "2026-11-30"
updated: "2026-12-01"
forks: 52
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 84
archived: false
flags: ["unverified"]
risk_notes: "README記載の成績は合成データ上のペーパートレード再生結果で、将来の収益を示すものではありません。実市場での有効性は未確認です。投稿はMITライセンスとGrok Botのクラウド環境での常時稼働を述べていますが、提示されたREADME本文ではGrok Bot環境の条件やライセンス条文を照合できません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134774091756523543"]
fetched_at: "2026-12-21T03:06:49.268152+00:00"
---

# Grok-Bot-Trader

## 出来ること

- READMEによると、Chief of Staffと6つの専門エージェントで構成されるペーパートレード用デスクです。市場観測、戦略生成と検証、相関を考慮した配分、リスク制御、ペーパー注文を行う構成が説明されています。READMEは、ライブ取引コードはなく、組み込みシミュレーターまたはAlpacaのペーパー口座を使うとしています。

## 目的・背景

- READMEは、戦略の研究・検証・ポートフォリオ管理・リスク管理・注文処理をエージェントごとに分け、意思決定を`.desk/`内のファイルで確認できる設計と説明しています。掲載のデモ成績は合成データでのアウトオブサンプル再生であり、README自身も予測ではないと明記しています。

## 依存関係

- READMEに記載された任意の研究モデル連携先はxai、gemini、openai、anthropic、openrouter、groq、mistral、deepseek、together、ollama、lmstudioです。既定では組み込み戦略テンプレートを使い、APIキーは不要と説明されています。

## 実行条件

- READMEはPython 3.10以上を掲げ、Grok Botを使わない場合は常時稼働するMacまたはLinuxで実行可能と説明しています。Grok Botクラウド環境の具体的条件は、提示されたREADME本文からは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Grok Botを使う場合は、README記載の文面「Install https://github.com/roan-maverick/grok-bot-trader on your cloud computer. Follow GROKBOT.md and set up the 7-agent trading desk to run 24/7.」をBotに送る手順です。通常のMac/Linuxでは、`git clone https://github.com/roan-maverick/grok-bot-trader.git && cd grok-bot-trader`、`bash scripts/setup.sh`、`bash scripts/start.sh`、`source .venv/bin/activate && gbt status`の順に実行するとREADMEにあります。

## 変更履歴

- 2026-12-21: 初回登録
