---
name: "Awesome ChatGPT Trading"
genre: "finance-quant"
url: "https://github.com/51bodila/awesome-chatgpt-trading"
repo: "51bodila/awesome-chatgpt-trading"
license: "unknown"
stars: 1022
language: "Python"
created: "2026-12-11"
updated: "2026-12-12"
forks: 119
open_issues: 3
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 18
size_kb: 6767
archived: false
flags: ["unverified"]
risk_notes: "READMEはバックテストに look-ahead がなく、実コストとホールドアウトを含むと説明しているが、検証期間・手数料の条件・実績の独立検証はこの資料から確認できない。実取引を有効にする条件は別資料（desk/LIVE.md）に委ねられており、ここでは確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/linfeng733/status/2132418481287258526"]
fetched_at: "2026-12-14T11:01:07.119524+00:00"
---

# Awesome ChatGPT Trading

## 出来ること

- 公式READMEは、量的取引を学ぶコース兼ツールキットとして、学習マップ、30日計画、44の取引戦略、13件の実行可能なPythonバックテスト、ChatGPT/Codex向け資料などを案内している。また、別経路として取引エージェントを用いるデスクを掲載し、READMEの説明では調査とペーパートレードが既定で、実取引は有効化するまでオフ。これらはREADMEの記述であり、独立した性能検証ではない。

## 目的・背景

- 量的取引の初学者向け学習資料と、戦略の設計・検証に使う資料やツールをGitHub上にまとめることを目的としている。READMEは「学習する」経路と「エージェントで取引する」経路の2つを掲げる。

## 依存関係

- READMEのデスク手順では、macOS/LinuxまたはWindows PowerShellでのインストール手順を案内している。APIキーを使う場合はOPENAI_API_KEY、ChatGPTプランを使う場合はcodex loginとVibe-Trading用のvibe-loginを記載。詳しい依存関係はこのREADME抜粋からは確認できない。

## 実行条件

- READMEに示されたデスクの最短手順は、リポジトリをクローンしてdeskへ移動し、OSに応じたinstallスクリプトを実行した後、AAPLを--dry-runで指定するもの。READMEはdry-runについて各ステップを表示し、呼び出しは行わないと説明している。コマンドの実行・実機確認はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの記載手順：

```bash
git clone https://github.com/51bodila/awesome-chatgpt-trading.git
cd awesome-chatgpt-trading
cd desk
./install.sh
.venv/bin/openai-tradingagents AAPL --dry-run
```

Windows PowerShellでは、リポジトリをクローンしてdeskへ移動した後、`powershell -ExecutionPolicy Bypass -File .\\install.ps1`、続けて`.venv\\Scripts\\openai-tradingagents.exe AAPL --dry-run`を実行する例が掲載されている。

## 変更履歴

- 2026-12-14: 初回登録
