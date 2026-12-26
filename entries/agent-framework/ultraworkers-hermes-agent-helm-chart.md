---
name: "hermes-agent-helm-chart"
genre: "agent-framework"
url: "https://github.com/ultraworkers/hermes-agent-helm-chart"
repo: "ultraworkers/hermes-agent-helm-chart"
license: "unknown"
stars: 150
language: "Shell"
created: "2026-04-12"
updated: "2026-04-12"
forks: 51
open_issues: 3
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 131
archived: false
flags: ["unverified"]
risk_notes: "非公式のコミュニティ製chart。operator-readyモードでは別の互換コントローラーが必要で、このリポジトリにはコントローラーは同梱されない。README記載の機能や設定例の実用性は独立検証していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2136673388483530923"]
fetched_at: "2026-12-26T07:02:34.146353+00:00"
---

# hermes-agent-helm-chart

## 出来ること

- Hermes AgentをKubernetesへ展開するHelm chart。既定の直接デプロイモードではDeployment、ストレージ、Secret、Service、Ingress、Istioなどのリソースを生成する。operator-readyモードではHermesTenant CRDと任意のtenant CRを生成できるが、実際に調整する互換コントローラーは別途必要。

## 目的・背景

- Hermesの可変データがHERMES_HOMEに保存されるため、永続化時は単一ライターとして扱う設計。READMEは、永続化を有効にした場合にreplicaCountを1、strategy.typeをRecreateにする制約を説明し、複数インスタンスには単一releaseの水平スケールではなく複数releaseを推奨している。

## 依存関係

- Helm chartとして利用する。operator-readyモードでは、クラスターに互換コントローラーが別途稼働している必要がある。

## 実行条件

- READMEの最短例はchartのディレクトリで `helm install hermes . --namespace hermes --create-namespace` を実行する構成。永続化を有効にした場合はreplicaCount=1およびstrategy.type=Recreateが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- chartのディレクトリで `helm install hermes . --namespace hermes --create-namespace` を実行する。設定例では `secrets.OPENROUTER_API_KEY` と `config.values.model.default` を指定している。

## 変更履歴

- 2026-12-26: 初回登録
