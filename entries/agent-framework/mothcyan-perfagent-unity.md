---
name: "PerfAgent"
genre: "agent-framework"
url: "https://github.com/MothCyan/PerfAgent-Unity"
flags: ["unverified"]
risk_notes: "最適化前後の数値はREADMEに記載された作者側のEditor内測定結果で、独立した再測定ではない。README自身が、Editorのオーバーヘッドを含むため絶対値ではなく差分を見るよう説明している。"
repo: "MothCyan/PerfAgent-Unity"
stars: 16
forks: 1
open_issues: 0
size_kb: 6365
language: "C#"
created: "2026-10-03"
updated: "2026-10-06"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 76
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132732398232272935"]
fetched_at: "2026-12-26T10:34:19.006343+00:00"
---

# PerfAgent

## 出来ること

- Unity EditorでProfilerデータを収集し、実行時データとプロジェクトコードを使って性能上の問題を調べる。READMEによると、指摘ごとに証拠、信頼度、修正案、実行可能な修正計画を表示し、スナップショットの保存とキャプチャ比較、HTML／Markdownレポートの出力に対応する。ルールエンジンはLLMなしでも利用でき、任意でOpenAI互換APIのLLMを設定できる。MCP橋渡しパッケージは任意で、外部からの変更操作は提供せず、修正はUnityパネルで人が確認して行うとREADMEにある。

## 目的・背景

- Unity Editor内でProfiler計測とコード監査をまとめ、性能問題の調査と修正案の確認を支援することを目的としたリポジトリ。READMEには、最適化前後のサンプルゲームを使ったEditor内測定結果が掲載されている。作者記載の結果であり、独立検証済みの性能効果としては扱えない。

## 依存関係

- READMEによると、主パッケージはUnity標準APIのみを使い、Newtonsoft、UniTask、EditorCoroutinesなどの第三者依存はない。MCP連携を使う場合は、別途MCP for Unity v10.2.0とリポジトリ内の橋渡しパッケージが必要。

## 実行条件

- README記載の環境はUnity 2022.3 LTS（リポジトリでは2022.3.62f2c1で検証）、URP 14.0.12の3D URPプロジェクト、Editor限定。プラットフォームはEditorのみで、ビルドへの組み込みを想定していない。LLM連携は任意で、OpenAI互換のEndpoint、モデル、API Keyを設定する。API KeyはローカルのEditorPrefsに保存するとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Unity 2022.3でリポジトリのプロジェクトを開く。
2. `Tools > PerfAgent > 打开性能诊断面板` を選ぶ。
3. 「跟随采集」を押す。READMEによると、Editorオーバーヘッドの基準計測後にPlayへ移行して記録する。
4. 「结论」タブで指摘、証拠、信頼度、修正案を確認する。
5. 必要ならパネルの「LLM 配置」でEndpoint、モデル、API Keyを設定する。LLMなしでもルールエンジンのレポートをHTML／Markdownで出力できる。

## 変更履歴

- 2026-12-26: 初回登録
