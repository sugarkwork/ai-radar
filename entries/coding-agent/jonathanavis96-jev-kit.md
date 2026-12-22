---
name: "jev-kit"
genre: "coding-agent"
url: "https://github.com/jonathanavis96/jev-kit"
repo: "jonathanavis96/jev-kit"
license: "MIT"
stars: 95
language: "Python"
created: "2026-09-19"
updated: "2026-11-13"
forks: 11
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 38
size_kb: 3799
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2122321417974727144"]
fetched_at: "2026-12-22T01:23:14.415362+00:00"
---

# jev-kit

## 出来ること

- READMEによると、JevをClaude Codeのツール呼び出し判定、サブエージェントの段階選択、検索、ブラウジング、レビューなどに接続するキットです。Airlockはルール表を先に適用し、曖昧な呼び出しをJevに判定させる構成と説明されています。コンパクション、ブラウザーエージェント、レビューなど一部機能はオプトインです。これらの機能説明と「measured results」はREADME著者の記述で、ここでは独立した実測として扱いません。

## 目的・背景

- READMEは、Jevをテキスト生成ではなく確率付きの型付き判断を返すSystem Oneモデルとして説明し、エージェントのループ内で判定役として使うための接続・運用機能をまとめたものとしています。

## 依存関係

- READMEに記載された要件はPython 3.10以上、Claude Code、TypeSafe JevのAPIキーです。各コンポーネントが共通のTYPESAFE_API_KEYを読むと説明されています。ネイティブWindowsではbash用インストーラーではなくdocs/INSTALL-WINDOWS.mdに従うよう記載されています。

## 実行条件

- READMEのバッジはLinux、WSL2、Windowsを掲げています。ネイティブWindowsでは専用手順が必要です。APIキーがなくてもインストールはできるものの、Jevによる判定はできず、コードのみのルールが動くとREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartでは、`git clone https://github.com/jonathanavis96/jev-kit.git ~/code/jev-kit`、`cd ~/code/jev-kit`、`install/install.sh`の順に実行します。続けて`~/.config/jev-kit/env`を作成し、権限を制限したうえでエディターから`TYPESAFE_API_KEY=...`を記入します。`install.sh`は既定ではsettings.jsonを書き換えず、設定用JSONを表示して停止すると説明されています。最初はshadowモードでログを確認し、その後必要なら`~/.config/airlock/mode`に`enforce`を設定する手順が記載されています。ネイティブWindowsは別手順です。

## 変更履歴

- 2026-12-22: 初回登録
