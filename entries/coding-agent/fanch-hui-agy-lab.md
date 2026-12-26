---
name: "AGY Lab"
genre: "coding-agent"
url: "https://github.com/Fanch-hui/agy-lab"
repo: "Fanch-hui/agy-lab"
license: "MIT"
stars: 956
language: "JavaScript"
created: "2026-11-26"
updated: "2026-12-26"
forks: 79
open_issues: 11
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 2263
archived: false
flags: ["unverified"]
risk_notes: "非公式プロジェクトです。READMEでは、2.40.0、2.41.1、2.41.2、2.42.0、2.43.0、2.43.1はパッチ検証済みで、実アカウント・UI・各環境の機能は利用者による確認待ちとされています。Windows ARM64、WSL 2、Linux、SSHなどは実験的または真機確認待ちの構成があります。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2136760681697530138"]
fetched_at: "2026-12-26T11:02:42.734370+00:00"
---

# AGY Lab

## 出来ること

- READMEによると、Antigravityデスクトップ版と独立CLI `agy-lab` から、OpenAI互換API（Chat Completions / Responses）、Claude（Anthropic Messages）、Google Gemini REST API、実験的なChatGPTサブスクリプション接続を利用できます。公式モデルと第三者モデルの同一セッション内での切替、複数のGoogle・ChatGPTアカウントの保存と手動切替、推論速度設定、セッション単位のOrchestrator選択、全体の子エージェントモデル制限に対応すると説明されています。CLIはモデル一覧表示とモデル指定での起動にも対応します。クラウド上のRemote AgentsではLab追加の第三者モデルを利用できないとREADMEに明記されています。

## 目的・背景

- READMEでは、第三者モデルをAntigravityのネイティブなモデル選択画面とOrchestratorに接続する、独立実行のデスクトップ版およびCLIとして紹介されています。Google・Antigravity・OpenAIとは無関係の非公式プロジェクトであり、利用者自身が正規に取得した公式アプリまたは `agy` CLI を用いてローカルで構築するよう案内しています。

## 依存関係

- デスクトップ版のインストールには、対応バージョンの公式Antigravityが必要です。macOSのインストーラーはPython 3.9以降が必要です。独立CLIは公式 `agy` CLI、Python 3.9以降、Node.js 22以降が必要とREADMEに記載されています。

## 実行条件

- README記載のデスクトップ版対応環境はmacOS Apple Silicon・Intel、Windows x64・ARM64、Windows WSL 2、Linux x64・ARM64、Linux SSHリモートホストです。対応する公式Antigravity版は構成ごとに異なります。独立CLIはmacOS、Windows、Linuxのx64・ARM64に対応し、記載された `agy` 版は1.5.16、1.5.25–1.5.32、1.6.3–1.6.4です。macOS IntelのGoogleモードやLinux x64 muslには追加の版条件があります。READMEは一部の構成を実験的または実機確認待ちとしています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- デスクトップ版は、対応する公式Antigravityを用意し、配布ZIPを完全に展開してからOS別の `Install.command` または `Install.cmd` を起動します。macOSではPython 3.9以降が必要です。CLIは公式 `agy` CLI、Python 3.9以降、Node.js 22以降を用意し、`INSTALL-CLI.txt` のある展開先で `python3 scripts/install_cli.py` を実行します（Windowsは `py -3 scripts/install_cli.py`）。その後 `agy-lab init` で設定例を作成し、`agy-lab models` でモデルを確認、`agy-lab --model MODEL_ID` で起動できます。

## 変更履歴

- 2026-12-26: 初回登録
