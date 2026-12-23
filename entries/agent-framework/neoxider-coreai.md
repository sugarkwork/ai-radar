---
name: "CoreAI"
genre: "agent-framework"
url: "https://github.com/NeoXider/CoreAI"
repo: "NeoXider/CoreAI"
license: "unknown"
stars: 7
language: "C#"
created: "2026-04-01"
updated: "2026-12-02"
forks: 4
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 42
size_kb: 351245
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2135714540327498140"]
fetched_at: "2026-12-23T19:17:21.972841+00:00"
---

# CoreAI

## 出来ること

- 公式READMEによると、アプリケーションに組み込むC#エージェントランタイムです。役割とプロンプト、モデルが呼び出せるC#ツール、複数文書からなるスキル、スコープ付きメモリ、プロバイダールーティング、ストリーミング中にツール呼び出しを実行するターンループを提供すると説明されています。ゲームを主な対象としつつ、エンジンに依存しないコアはnetstandard2.1 DLLとしてCLIやサービスなどの.NETホストでも使えると記載されています。

## 目的・背景

- READMEは、LLM APIの周囲にあるツール許可、ツール名の誤りへの対処、長い会話のコスト管理、プレイヤーごとのメモリ管理、ターン失敗時の通知を扱うランタイム層をプロジェクトの役割として説明しています。ゲームロジックは利用側が所有する構成です。

## 依存関係

- Unity向けREADMEのクイックスタートでは、NuGetForUnity経由のMicrosoft.Extensions.AI 9.10.2を案内し、Unityでは10.xを読み込めないと記載しています。Git依存関係としてVContainer、MessagePipe、UniTaskを挙げています。ローカルモデル利用時はLLMUnityを使い、HTTP APIだけを使う場合はLLMUnityパッケージを削除する手順です。

## 実行条件

- READMEではUnity 6000.0以降を対象として示しています。プロバイダー実行には「CoreAI → Setup → Modules → LLM Providers → Enable Providers」でCOREAI_LLMを有効にする必要があり、無効時はシーンがscripted/stub clientsで動くと説明されています。バックエンドはLLMUnity経由のローカルGGUFまたはOpenAI互換エンドポイントです。通常の.NETホスト向けにはnetstandard2.1 DLLとdotnetコマンドによる実行例もあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- UnityではPackage Managerの「Add package from Git URL」から、まず `https://github.com/NeoXider/CoreAI.git?path=Assets/CoreAI`、続けて `https://github.com/NeoXider/CoreAI.git?path=Assets/CoreAiUnity` を追加します。NuGetForUnityでMicrosoft.Extensions.AI 9.10.2を導入し、メニューの「CoreAI → Setup → Install Git Dependencies」で依存関係を導入します。「CoreAI → Setup → Create Chat Demo Scene」でシーンを作り、LLM Providersを有効化して「CoreAI → Settings」でバックエンドを選んだ後、Playして入力します。C#コード例ではAgentBuilderにシステムプロンプト、DelegateLlmTool、メモリ、AgentMode.ToolsAndChatを設定してBuildし、CoreAi.AskAsyncから役割名を指定して問い合わせます。

## 変更履歴

- 2026-12-23: 初回登録
