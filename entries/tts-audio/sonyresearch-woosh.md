---
name: "Woosh"
genre: "tts-audio"
url: "https://github.com/SonyResearch/Woosh"
repo: "SonyResearch/Woosh"
license: "Apache-2.0"
stars: 428
language: "Python"
created: "2025-11-25"
updated: "2026-09-11"
forks: 28
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 501173
archived: false
flags: ["unverified"]
risk_notes: "元投稿はWoosh-DFlowを蒸留版として説明しているが、添付READMEではその説明を確認できない。コードの大部分はMIT、Woosh-VFlow／Woosh-DVFlowのコードはApache-2.0、公開重みはCC-BY-NCとREADMEに記載されており、リポジトリ全体のライセンス表示Apache-2.0とは対象が異なる。重みの利用条件を確認する際は個別の条件を参照。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/cutetoxicguy/status/2137979462566158843"]
fetched_at: "2026-12-30T20:43:52.231694+00:00"
---

# Woosh

## 出来ること

- 公式READMEによると、Woosh-AEは音声の潜在表現のエンコード／デコード、Woosh-CLAPはテキストと音声の整合モデル、Woosh-Flow／Woosh-DFlowはテキスト条件付きまたは無条件の音声生成、Woosh-VFlowは任意のテキストプロンプトを加えられる動画からの音声生成に対応する。テストスクリプトは生成音声を`.wav`、生成動画を`.mp4`として`outputs/`へ出力すると記載されている。効果の品質や実用性はREADMEだけでは独立に確認できない。

## 目的・背景

- Sony AIが開発した音響効果生成モデルの推論コードと公開重みを提供するリポジトリ。READMEは各モデルの説明と技術レポートを案内している。

## 依存関係

- READMEは環境管理にuvを使い、CPUまたはCUDA向けの依存環境を`uv sync --extra cpu`または`uv sync --extra cuda`で同期する手順を示す。

## 実行条件

- README記載の手順では、事前にuvをインストールし、モデル重みをGitHub Releasesから取得して展開し、`checkpoints/MODEL_NAME`に配置する。CPUまたはCUDA向け環境を同期後、各`test_Woosh-*.py`を`uv run`で実行できる。FlowとDFlowにはローカルGradioデモも用意されている。READMEには必要なハードウェア仕様や対応OSの明記はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install uv`でuvを用意する。2. `uv sync --extra cpu`または`uv sync --extra cuda`を実行する。3. Releasesから重みを取得・展開し、チェックポイントを指定フォルダに置く。4. 例として`uv run test_Woosh-Flow.py`を実行する。Flowのデモは`uv run gradio_Woosh-Flow.py`で起動する。

## 変更履歴

- 2026-12-30: 初回登録
