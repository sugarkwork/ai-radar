---
name: "PumpGrok"
genre: "finance-quant"
url: "https://github.com/swcstudiospace/PumpGrok"
repo: "swcstudiospace/PumpGrok"
license: "AGPL-3.0"
stars: 266
language: "Python"
created: "2026-08-26"
updated: "2026-12-21"
forks: 99
open_issues: 11
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 8960
archived: false
flags: ["unverified"]
risk_notes: "README内で機能説明に重複と表現差がある（例: paperコマンドの初期化処理について「拒否する」説明と「フォルダ・鍵・台帳を先に作成する」説明が併記）。実行時の挙動は未確認。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134820145138954668"]
fetched_at: "2026-12-21T03:17:52.236595+00:00"
---

# PumpGrok

## 出来ること

- READMEによると、10の専門役割と35個のスキルでSolana memecoinの調査・リスク確認・チケット運用を行うエージェント指示一式。CLIはJupiterの見積もり、mint/freeze権限、優先手数料、保有者集中度を読み取り、チケットとpaper ledgerを管理する。記録済みデータセットを使うpaper実行モードも説明されている。READMEは、実資金運用レベルはなく、liveモードは終了コード3で拒否すると記載している。

## 目的・背景

- AIエージェントをSolana memecoin deskの調査・運用補助に使うための構成。READMEは、製品に戦略や収益主張は含まれず、paper/research用途であると説明している。

## 依存関係

- README記載の要件は、agents/、skills/、rules/を読み込めるGrok Bot、Cursor、Claude Code、またはGrok Buildと、uv経由のPython 3.12。uv.lockで依存関係を固定すると記載。公開エンドポイントの読み取りにはAPIキー不要とされ、任意のSolana RPC URLはPUMPGROK_RPC__ENDPOINTSで指定できる。

## 実行条件

- 作業ファイルはvar/以下に置く構成。READMEにある基本確認は ./scripts/check.sh。CLIのhelp表示例は uv run pumpgrok tools market.price --help など。paper実行例は pumpgrok run --mode paper --once --replay <dir> で、記録データセットを使う。paper buy/sellコマンドはcurve readerの検証が済むまでunavailableで拒否するとREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリ内で uv sync によりロック済み依存関係を導入し、./scripts/check.sh を実行する手順がREADMEに記載されている。Grok Botの完全な初期設定はSETUP.mdに案内されている。任意の読み取り系CLIは uv run pumpgrok tools market.price --help などで引数を確認できる。README記載の説明であり、手順の実行結果は確認していない。

## 変更履歴

- 2026-12-21: 初回登録
