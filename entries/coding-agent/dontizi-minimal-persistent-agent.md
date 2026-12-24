---
name: "minimal-persistent-agent"
genre: "coding-agent"
url: "https://github.com/DonTizi/minimal-persistent-agent"
repo: "DonTizi/minimal-persistent-agent"
license: "Apache-2.0"
stars: 0
language: "Jupyter Notebook"
created: "2026-12-24"
updated: "2026-12-24"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 54
archived: false
flags: ["unverified"]
risk_notes: "README記載の動作・機能は独立に検証していません。実用性と再現性は未確認です。READMEでは本体をmacOS・Python 3.14でテストしたとし、Windowsでは動作しないと記載しています。ノートブック起動にはrequirements.txtのインストール手順があります。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2136117453059158231"]
fetched_at: "2026-12-24T18:49:16.738085+00:00"
---

# minimal-persistent-agent

## 出来ること

- READMEによると、Claude CodeとCodexで同じ会話ログを共有し、再起動後も会話を継続できます。最大3つのスレッドを並行して動かし、各スレッドはファイルを読んで報告します。変更は番号付きカードとして待機し、`approve` コマンドで適用します。`beat` はコードで目標を確認し、未達時にモデルを起動するコマンドとして説明されています。

## 目的・背景

- 会話状態をプロジェクト内の `.agent/` に保存し、AI作業中に状態ファイルをロックせず、スレッドの再開・消失・置き換えに対応する設計をREADMEが説明しています。作者は学習用プログラムであり製品ではないと記載しています。

## 依存関係

- READMEは約400行のPythonで依存なしと説明しています。本体の利用にはPython 3とClaude CodeまたはCodexのインストール・サインインが必要です。ノートブックを起動する手順には `requirements.txt` のインストールが含まれています。

## 実行条件

- READMEの記載ではmacOS・Python 3.14でテスト済みで、Windowsでは動作しません。メッセージとスレッドが読むファイルは選択したAIツールへ送信されます。Tailscale Funnelはページをインターネット全体に公開するため使用しないよう記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、対象プロジェクトで `python3 /path/to/minimal-persistent-agent/agent.py say "質問"` を実行します。AIを切り替える場合は `--ai codex` を付けます。変更カードは内容を確認してから `approve 1` で適用します。

## 変更履歴

- 2026-12-24: 初回登録
