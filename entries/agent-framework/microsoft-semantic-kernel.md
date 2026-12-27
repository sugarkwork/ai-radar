---
name: "Microsoft Semantic Kernel"
genre: "agent-framework"
url: "https://github.com/microsoft/semantic-kernel"
flags: ["unverified"]
risk_notes: "READMEはSemantic KernelをMicrosoft Agent Frameworkの後継元として案内しています。READMEの記載ではAgent Framework 1.0が提供済みですが、Semantic Kernelの今後の保守・サポート状況はこの資料だけでは確定できません。"
repo: "microsoft/semantic-kernel"
stars: 28918
forks: 4940
open_issues: 492
size_kb: 108416
language: "C#"
created: "2023-02-27"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 51
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/AKhomssi/status/2136937849090200040"]
fetched_at: "2026-12-27T03:32:26.242801+00:00"
---

# Microsoft Semantic Kernel

## 出来ること

- 公式READMEによると、モデル非依存のSDKとしてAIエージェントやマルチエージェントシステムの構築・調整・デプロイに使えます。プラグイン、メモリ、計画機能、複数エージェントの協調、ベクトルDB連携、テキスト・画像・音声入力などが機能として紹介されています。これらはREADMEの説明であり、個別環境での動作や効果は確認していません。

## 目的・背景

- READMEは、単純なチャットボットから複雑なマルチエージェントのワークフローまでを構築するためのSDKと説明しています。また、冒頭でMicrosoft Agent FrameworkをSemantic Kernelの後継として案内しています。

## 依存関係

- READMEの例ではPythonパッケージ `semantic-kernel`、または.NETパッケージ `Microsoft.SemanticKernel` と `Microsoft.SemanticKernel.Agents.Core` を導入します。例のAzure OpenAI接続では、デプロイ名・エンドポイント・APIキーを環境変数で設定します。OpenAI接続用の環境変数例もあります。

## 実行条件

- README記載の要件はPython 3.11〜3.14、.NET 11.0以降、Java JDK 17以降で、対応OSはWindows・macOS・Linuxです。Javaのビルド手順は別の公式リポジトリのBUILD.mdへ案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pythonの例では、`pip install semantic-kernel` で導入し、`ChatCompletionAgent` と `AzureChatCompletion` を使ってエージェントを作成し、`get_response` にメッセージを渡します。Azure OpenAIのAPIキー設定例もREADMEにあります。これは公式READMEに掲載された手順で、ここでは実行確認していません。

## 変更履歴

- 2026-12-27: 初回登録
