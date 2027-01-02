---
name: "NVIDIA-labs Object Oriented Agents (NOOA)"
genre: "agent-framework"
url: "https://github.com/NVIDIA-NeMo/labs-OO-Agents"
repo: "NVIDIA-NeMo/labs-OO-Agents"
license: "unknown"
stars: 2494
language: "Python"
created: "2026-07-20"
updated: "2026-12-30"
forks: 345
open_issues: 167
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 33866
archived: false
flags: ["unverified"]
risk_notes: "X投稿にあるGPT-6.1 Solの通過率向上とKimi K3の入力トークン削減は、添付READMEの範囲では確認できないため、掲載情報として扱わない。READMEはNOOAをresearch softwareとし、LLM生成コードの実行にはOSレベルの隔離が必要と説明している。ネイティブWindowsは未サポートで、WSL 2の使用を案内している。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/CY160909/status/2126524985917276656"]
fetched_at: "2027-01-02T03:41:15.190612+00:00"
---

# NVIDIA-labs Object Oriented Agents (NOOA)

## 出来ること

- PythonクラスでAIエージェントの状態、機能、プロンプト、型付きインターフェースを表現する。メソッド本体が`...`の箇所はLLM駆動の処理となり、通常のメソッド本体は決定的なPython処理として実行される。モデル非依存のフレームワークとして説明されている。

## 目的・背景

- プロンプト、ツール、コールバック、ワークフローを別々の抽象として扱う方式に対し、それらをPythonクラスへまとめるオブジェクト指向のインターフェースを提供する。READMEは、Pythonでのテスト、トレース、リファクタリング、バージョン管理のワークフローに沿う設計と説明している。

## 依存関係

- コアパッケージにはモデルプロバイダーSDKが含まれず、利用するアダプターごとに`nooa[openai]`、`nooa[anthropic]`、`nooa[litellm]`などのextraを追加する。CLIなどの任意サブパッケージは個別配布またはextraで導入する。

## 実行条件

- Pythonプロジェクトで`uv`を使うQuick Startが示されている。ネイティブWindowsはサポート対象外で、READMEはWSL 2を案内している。生成コードを実行するエージェントは、コンテナやVMなどOSレベルで隔離された環境内で動かすようREADMEが注意している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `uv init my-agent-project`でプロジェクトを作成し、`uv add "nooa[cli]"`でCLIを導入する。`uv run nooa connect`を実行し、プロバイダーまたはエンドポイント、APIキー、モデル名、エイリアスを設定する。接続確認では実際のリクエストが送信され、プロバイダー料金が発生する場合があるとREADMEに記載されている。

## 変更履歴

- 2027-01-02: 初回登録
