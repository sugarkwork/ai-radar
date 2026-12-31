---
name: "Daming-OS"
genre: "agent-framework"
url: "https://github.com/dylanma8232-art/Daming-OS"
repo: "dylanma8232-art/Daming-OS"
license: "unknown"
stars: 46
language: "Python"
created: "2026-06-23"
updated: "2026-12-28"
forks: 2
open_issues: 2
commits_30d: 21
commit_cadence: "daily"
commits_90d: 100
size_kb: 11036
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはREADMEでCC BY-NC-SA 4.0と記載されているが、測定値ではunknown。READMEの記載とLICENSEファイル本文の照合は未実施。投稿内で紹介された個別プラグインと本リポジトリの関係は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/beautysheep1/status/2137987516363907188"]
fetched_at: "2026-12-31T20:59:26.128618+00:00"
---

# Daming-OS

## 出来ること

- 公式READMEは、ローカルの長期記憶と再利用可能な操作手順をAIアシスタントに提供すると説明している。個人用Museでは、記憶の検索や手順の再利用を明示的に求めた場合に使う設計で、通常の作業では自動注入しない。MCP Server、ライフサイクルHook、SQLite FTS5を使った記憶検索などを記載。

## 目的・背景

- READMEによると、Museのネイティブ記憶を正本として保ちつつ、補助的にローカル記憶、手順書の版管理、再利用時のフィードバックを扱う。確認済みの手順は作業領域に保存し、失敗イベントを振り返りに使う構成。

## 依存関係

- README記載ではコアに第三者ライブラリは不要。Python 3.9以上、SQLite FTS5が必要。意味検索などの任意拡張には追加依存があり、例としてsemantic拡張を案内している。

## 実行条件

- READMEのMuse導入手順は、Muse仮想マシンのソースルート、Python 3.9以上、venv、SQLite FTS5、永続的に書き込み可能なHOME、および取得可能なビルド依存を前提とする。データは実行環境内に保存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `python3 -m venv "$HOME/.venvs/daming"`、`"$HOME/.venvs/daming/bin/python" -m pip install --no-deps .`、`"$HOME/.venvs/daming/bin/daming-os" muse install-skill` の順に実行する。その後doctorの状態を確認してセッションを再起動し、導入済みスキルを確認する。

## 変更履歴

- 2026-12-31: 初回登録
