---
name: "101-percent-of-astra-6.3"
genre: "coding-agent"
url: "https://github.com/51bodila/101-percent-of-astra-6.3"
repo: "51bodila/101-percent-of-astra-6.3"
license: "MIT"
stars: 1444
language: "PowerShell"
created: "2026-12-17"
updated: "2026-12-18"
forks: 83
open_issues: 0
commits_30d: 20
commit_cadence: "daily"
commits_90d: 20
size_kb: 5223
archived: false
flags: ["unverified"]
risk_notes: "インストール手順およびREADME記載の動作・効果は、この確認では実行・独立検証していない。READMEの説明はリポジトリ作者による記述。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/NFT_Chen/status/2134591307456930293"]
fetched_at: "2026-12-21T03:16:37.402595+00:00"
---

# 101-percent-of-astra-6.3

## 出来ること

- READMEによると、Codex向けの16個のAgent Skills、AGENTS.mdに追加する10個のルール、`codex -p astra`で起動するプロファイルをまとめて導入する。スキルは指示・作業内容に応じて使う構成と説明されている。

## 目的・背景

- 作者は、GPT-6.3 Astraを使うCodex環境に、作業別スキルと共通ルール、専用プロファイルをまとめて設定することを目的としている。ベンチマーク上の費用・スコアに関する記述はREADMEが引用するローンチページに基づく作者の説明であり、この確認では独立検証していない。

## 依存関係

- README記載の要件は、GPT-6.3 Astraを利用できるCodex CLIまたはデスクトップアプリ。プロファイル起動にはCodex 0.134.0以降、`/goal`には0.178.0以降が必要とされる。プラグイン方式はCodex 0.178.0でテストしたとREADMEに記載がある。

## 実行条件

- READMEにはWindows、Linux、macOS向けの導入手順がある。macOS/Linuxはリポジトリをcloneして`bash install.sh`、Windowsは`powershell -ExecutionPolicy Bypass -File .\\install.ps1`を実行する。導入後は新しいCodexセッションで`codex -p astra`を起動し、必要に応じて`$astra-tune-instructions`を一度実行、変更の受け入れ前に`$astra-verify-done`を使う手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 公式リポジトリをcloneする。2. 実行前に`install.sh`または`install.ps1`を読む。3. OSに応じたインストーラーを実行する。4. `codex -p astra`で新しいセッションを開始する。5. 既存のAGENTS.mdやプロンプトがある場合は`$astra-tune-instructions`を実行し、大きな変更の確認に`$astra-verify-done`を使う。プラグイン方式では`codex plugin marketplace add 51bodila/101-percent-of-astra-6.3`と`codex plugin add 101-percent-of-astra@51bodila`を使うとREADMEに記載されている。

## 変更履歴

- 2026-12-21: 初回登録
