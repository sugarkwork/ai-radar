---
name: "Introducing Amazon Bedrock Managed Agents for OpenAI (preview)"
genre: "article"
url: "https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/"
published: "2026-12-28"
flags: []
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
risk_notes: ""
sources: ["https://x.com/TiagerBao/status/2138210285001572625"]
fetched_at: "2026-12-30T14:27:46.839006+00:00"
---

# Introducing Amazon Bedrock Managed Agents for OpenAI (preview)

## テーマ

- Amazon Bedrock Managed Agents for OpenAI（プレビュー）の仕組みと利用開始手順。AWSがCodex harnessのエージェントループとセッション状態を管理し、ツール実行を利用者が管理する環境に置く構成を紹介する。

## 著者の主張

- AWSの著者は、長時間・複数段階のエージェント処理、永続セッション、コンテキスト圧縮、任意の並列サブエージェント、途中の指示変更やキャンセルを機能として説明している。モデル推論とセッション状態はBedrock側にあり、ローカルコマンドやSTDIO MCPは実行環境、リモートMCPはAgentCore gateway経由で利用する構成。IAM roleとSigV4を使い、APIキーなしで呼び出す例がある。これらは記事でのAWSの説明であり、独立した動作検証結果ではない。

## 裏取り・注意点

- 記事には段階的なAPI手順とPython例があり、前提として利用可能リージョンのAWSアカウント、対応OpenAIモデルへのアクセス、IAM role、Python 3.12以降、AWS CLI v2、openai[bedrock]およびboto3を挙げる。root userとIAM userは拒否されると記載。実行環境なしの例はセッション状態を扱うもので、ツール実行のテストではない。記事はプレビューで別料金なし、モデル推論と利用AWSリソースは通常料金と説明する。実用性・再現性は独立確認していないためunverified。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- AWS公式記事（Fahad Ahmed、Henry Ipince、2026-12-28）。記事内の手順・要件・機能説明を参照。

## 変更履歴

- 2026-12-30: 初回登録
