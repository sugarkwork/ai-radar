---
name: "CodingDINO"
genre: "3d-motion"
url: "https://github.com/Skywalker-yqz/CodingDINO"
repo: "Skywalker-yqz/CodingDINO"
license: "Apache-2.0"
stars: 180
language: "Python"
created: "2026-12-01"
updated: "2026-12-05"
forks: 8
open_issues: 4
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 73041
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明に基づく登録。再構成品質や記載されたベンチマーク性能は独立検証していない。Blender実行にはREADME記載のBlender 5.0.1 jailが必要。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131350789016760597"]
fetched_at: "2026-12-27T18:15:06.518664+00:00"
---

# CodingDINO

## 出来ること

- 画像・動画の内容を、SVG・HTML・Three.js・Blenderなどの実行可能なプログラムとして表現するVision-to-Codeフレームワーク。READMEによると、ハーネスを使う構成では生成したコードのレンダリングを確認して修正でき、単一パスでコードを生成するCodingDINO-Singleも提供される。

## 目的・背景

- コードを画像・動画の見た目、形状、時間的変化を表す構成的な表現として扱い、モデルがその表現を確認・推論・編集できるようにする。READMEは、レンダリング結果との一貫性を用いた自己学習と、Agentic RLを含む訓練枠組みを説明している。性能比較はREADMEに記載された著者側の報告であり、独立実測ではない。

## 依存関係

- README記載のエージェント環境はLinux、Python 3.12以降、OpenHands、Gym runtime、および対象タスク用レンダラーを必要とする。モデルサーバーは互換性のあるvLLM GPU環境を使用し、推論クライアントはOpenAI互換のchat completions endpointへ接続する。動画ではffmpegとffprobeが必要。

## 実行条件

- コードチェックアウトと互換チェックポイントおよび対応tokenizerを用意し、ハーネス設定YAMLで各ランタイムのパスを指定する。READMEはエージェントとモデルサーバーを別環境で実行できると説明している。BlenderタスクではBlender 5.0.1 jailを設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、リポジトリを取得して互換チェックポイントとtokenizerを用意する。ハーネスYAMLの`context_tokenizer`、`shell_base`、対象タスクの`runtime_profiles`などのパスを設定し、外部vLLM endpointを起動してから、リポジトリrootで推論クライアントを実行する。READMEは具体的な起動例と追加設定をQuick Startおよびハーネスガイドに案内している。

## 変更履歴

- 2026-12-27: 初回登録
