---
name: "Aletheore"
genre: "coding-agent"
url: "https://github.com/Aletheore/Aletheore"
repo: "Aletheore/Aletheore"
stars: 767
forks: 134
open_issues: 91
size_kb: 85105
language: "Python"
created: "2026-07-13"
updated: "2026-12-24"
archived: false
license: "AGPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/hsianghui/status/2133784207008890979"]
fetched_at: "2026-12-24T11:01:42.183593+00:00"
---

# Aletheore

## 出来ること

- リポジトリを走査して依存関係のグラフを作成し、CLIまたはMCP経由でファイルやシンボルの定義、参照元、関連テスト、変更影響などを照会できます。READMEによると、決定的なローカルスキャナーはLLMを呼び出しません。テスト候補の提示はテスト実行や網羅性の証明ではありません。

## 目的・背景

- コード変更がどこに影響するかを把握し、コーディングエージェントやレビュー時にリポジトリ内の根拠を照会できるようにするツールです。

## 依存関係

- README記載の導入方法ではuvまたはpipxを使い、初回実行時にCLIと依存パッケージをダウンロードします。スキャナー自体はLLMを呼び出しません。レジストリ照会と任意のスキャナー連携ではネットワークを使う場合があります。

## 実行条件

- 自分のリポジトリをスキャンする手順はPython 3.11–3.14とpipxが必要です。サンプル実行にはuvとGitが必要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- サンプルを試す場合は `uvx --python 3.12 aletheore demo --plain` を実行します。自分のリポジトリでは `pipx install aletheore`、`aletheore scan .`、`aletheore dashboard .` の順に実行し、表示されたローカルURLを開きます。MCP設定例は `aletheore mcp-install . --target cursor` です。

## 変更履歴

- 2026-12-24: 初回登録
