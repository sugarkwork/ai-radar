---
name: "Pirate Context Protocol (PCP)"
genre: "agent-framework"
url: "https://github.com/thom-heinrich/piratecontextprotocol"
flags: ["unverified"]
risk_notes: "READMEによると、リンクを知る人はその権限を利用できます。また書き込みにもGETを使うため、プリフェッチで最初の書き込みが発生する可能性があります。リンク共有時は権限を確認してください。"
repo: "thom-heinrich/piratecontextprotocol"
stars: 850
forks: 27
open_issues: 4
size_kb: 6155
language: "Python"
created: "2026-12-20"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 27
commits_90d: 27
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Ryrenz/status/2136312235408396658"]
fetched_at: "2026-12-25T17:23:14.539823+00:00"
---

# Pirate Context Protocol (PCP)

## 出来ること

- ブラウザーまたはWebツールから開けるHTTPSリンクを通じて、AIエージェントにアプリケーションのデータや操作を提供します。所有者がリンクごとに許可する読み取り・変更を決められます。READMEにはMCPサーバー接続、読み取り専用JSONエンドポイント接続、端末上のファイル共有、ダッシュボードでのリンクとアクセス管理が挙げられています。

## 目的・背景

- Webアクセスができるエージェントに、専用プラグインなしで管理下のアプリケーションへの範囲指定されたアクセスを共有するためのオープンプロトコルとして説明されています。READMEでは、アプリ所有者がエージェントにアクセスを共有する用途と、MCPがAIアプリケーションへのツール・データソース統合を行う用途を区別しています。

## 依存関係

- READMEのローカル実行手順ではPython 3.11以降を使用し、リポジトリのルートで仮想環境を作成して `python -m pip install .` を実行します。その後 `pcp cockpit` でダッシュボードを起動します。

## 実行条件

- README記載のチェックアウトからの実行条件はLinux、macOSまたはWSL、Python 3.11以降です。エージェント側にはリンクを開けるブラウザーまたはWebツールが必要です。スタンドアロンのリスナーは `pcp serve --host 127.0.0.1` で起動し、既定のポートは8765と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの手順でPython仮想環境を作成し、有効化します。
2. `python -m pip install .` を実行します。
3. `pcp cockpit` を起動してワークスペースとアプリケーションを設定します。
4. エージェントに共有するリンクの権限を選びます。MCP接続では、ダッシュボードの「Applications → PCP → MCP」から信頼できる読み取りを一度実行し、渡すフィールドを選んで「Save mapping」を行う手順がREADMEにあります。

## 変更履歴

- 2026-12-25: 初回登録
