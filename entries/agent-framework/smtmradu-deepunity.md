---
name: "DeepUnity"
genre: "agent-framework"
url: "https://github.com/smtmRadu/DeepUnity"
flags: ["unverified"]
risk_notes: "READMEにある機能・性能の記述は独立に検証していないため、実用性と再現性は未確認。特にRTFや初回音声生成時間などの性能値は、記載された条件の範囲での作者側の主張。"
repo: "smtmRadu/DeepUnity"
stars: 19
forks: 2
open_issues: 0
size_kb: 7529865
language: "C#"
created: "2023-05-28"
updated: "2026-09-13"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2135774937516580882"]
fetched_at: "2026-12-23T19:10:27.120269+00:00"
---

# DeepUnity

## 出来ること

- READMEでは、Unity環境内でニューラルネットワークと強化学習ツールを使い、エージェントを学習させるフレームワークと説明されている。ほかにLLM、音声合成、音声認識、NPC向け機能も記載されているが、ここではREADMEの説明として扱う。

## 目的・背景

- UnityのGameObjectやComponentで作った2Dまたは3Dエージェントに観測・行動・報酬・エピソード終了条件を設定し、Unity内で強化学習を行う用途。READMEはML Agentsに似たセットアップフローと説明している。

## 依存関係

- README記載の対象はUnity 2022.3.43f1 LTS。エージェントはUnityのGameObjectとComponentを使って作成する。

## 実行条件

- READMEによると、InferenceとTrainingの実行デバイスを設定でき、グラフィックカードがない場合は両方をCPUに設定できる。GPUアクセラレーション対応もREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. UnityでGameObjectとComponentを使い、2Dまたは3Dエージェントを作る。2. `Agent`を継承した振る舞いスクリプトを作成してエージェントのGameObjectに付ける。READMEでは`DecisionRequester`も自動で付くとしている。3. 観測空間と連続・離散アクション数を設定し、`CollectObservations()`と`OnActionReceived()`をオーバーライドする。必要に応じて`Heuristic()`と`OnEpisodeBegin()`も実装する。4. `AddReward()`または`SetReward()`で報酬を設定し、必要な場合に`EndEpsiode()`でエピソードを終了する。5. 準備ができたらBakeを押す。READMEでは、振る舞い、ニューラルネットワーク、ハイパーパラメータのアセットが`Assets/`内の振る舞い名フォルダに作成されるとしている。

## 変更履歴

- 2026-12-23: 初回登録
