---
name: "RedRSI-Serve"
genre: "model-serving"
url: "https://github.com/redai-studio/RedRSI-Serve"
repo: "redai-studio/RedRSI-Serve"
license: "unknown"
stars: 73
language: "Python"
created: "2026-12-10"
updated: "2026-12-14"
forks: 14
open_issues: 3
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 3039
archived: false
flags: ["prompt-injection", "unverified"]
risk_notes: "READMEのAIコーディングエージェント向け手順は、リポジトリのクローンとコマンド実行を指示しています。外部資料内の指示として扱い、実行していません。 READMEの性能値は作者側の報告で、独立検証していません。READMEは検証レイテンシを約90%削減したとしていますが、投稿の「最適化と検証時間を約90%削減」と同一の指標かは確認できません。GitHub API上のライセンス情報はunknownですが、READMEにはApache 2.0のバッジがあります。ライセンス条件は取得済み資料だけでは確定できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/crazyMLguy/status/2132318489398685972"]
fetched_at: "2026-12-15T04:32:47.293925+00:00"
---

# RedRSI-Serve

## 出来ること

- READMEは、SGLang、vLLM、vLLM-Ascendを対象に、GPU/NPUクラスター上のLLM・マルチモーダルVLM推論サービングを最適化するシステムと説明しています。複数の専門エージェントが並行してボトルネックに取り組み、ワークフローを更新するとしています。README記載の性能値は作者側の報告です。

## 目的・背景

- READMEによると、目的はモデル重みを変更せず、数値精度を保ちながら推論サービングを最適化することです。

## 依存関係

- READMEは制御プレーン、スケジューラ、Terminal TUI、Web Observatoryについて、Python 3.9以上の標準ライブラリで動き、必須の外部pipパッケージはないと記載しています。ライブ実行には、事前導入済みのSGLang、vLLMまたはvLLM-Ascend、ローカルモデルチェックポイント、およびOpenAI互換LLM APIエンドポイントが必要とされています。

## 実行条件

- README記載のライブ実行条件は、NVIDIA GPUとSGLangまたはvLLM、あるいはHuawei Ascend NPUとvLLM-Ascend、ローカルモデルチェックポイント、およびソルバーエージェント用のOpenAI互換LLM APIエンドポイントです。Python 3.9以上が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順例では、リポジトリをクローンして `./redrsi-serve doctor --model /path/to/your/local/model` で環境を確認します。`.redrsi.env.example` を `.redrsi.env` にコピーし、OpenAI互換エンドポイント、APIキー、モデル名を設定して `doctor --check-api` で接続を確認します。その後、モデルパス、`--engine-src auto`、`--engine-kind auto`、`--minimal-baseline`、`--allow-cold-restart`、`--max-minutes 30` を指定して起動する例があります。これは文書に記載された手順であり、実行していません。

## 変更履歴

- 2026-12-15: 初回登録
