---
name: "NVIDIA Agent Skills and Plugins"
genre: "agent-framework"
url: "https://github.com/NVIDIA/skills"
repo: "NVIDIA/skills"
flags: ["unverified"]
risk_notes: "投稿の523件、422.4Kインストール、全件無料という数値・料金条件は添付READMEでは確認できない。個別プラグインや製品の利用条件は別途確認が必要。"
stars: 4566
forks: 645
open_issues: 24
size_kb: 51741
language: "Python"
created: "2026-02-25"
updated: "2026-12-19"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Walrus_systems/status/2121562910333833348"]
fetched_at: "2026-12-21T07:58:20.578021+00:00"
---

# NVIDIA Agent Skills and Plugins

## 出来ること

- NVIDIA製ソフトウェア向けのエージェント用スキルとプラグインを探して導入できる。READMEではCUDA-X、ロボティクス、シミュレーション、RAGなどの用途を紹介している。プラグインは製品のスキルと、必要に応じてローカルMCPサーバーをまとめる。

## 目的・背景

- 製品別リポジトリで管理されるスキルとプラグインの公式カタログ。NVIDIAは毎日同期し、公開前に署名、スキャン、評価を行うと説明している。個別スキルの動作や評価結果は未検証。

## 依存関係

- スキルのCLI経由の導入には skills CLI v1.5.16以降が必要。READMEの導入例はnpxを使用する。製品固有の依存関係はこのREADMEの範囲では不明。

## 実行条件

- READMEはClaude Code、Codex、Cursor、Gemini CLI、Google Antigravityなどの導入先を示す。古いskills CLIではClaude Codeにスキルが表示されない場合がある。OS要件は添付範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Codex向けには `npx skills add nvidia/skills --agent codex` を実行し、CLIでスキルと導入先を選ぶ。導入後はエージェントがスキルを読み込む際に利用可能になる。導入前の一覧確認には `npx skills add nvidia/skills --list` を使う。

## 変更履歴

- 2026-12-22: 初回登録
