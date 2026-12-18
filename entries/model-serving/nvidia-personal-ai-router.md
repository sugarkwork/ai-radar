---
name: "NVIDIA Personal AI Router (PAIR)"
genre: "model-serving"
url: "https://github.com/NVIDIA/Personal-AI-Router"
repo: "NVIDIA/Personal-AI-Router"
license: "Apache-2.0"
stars: 1843
language: "Go"
created: "2026-07-02"
updated: "2026-12-17"
forks: 326
open_issues: 84
commits_30d: 59
commit_cadence: "daily"
commits_90d: 100
size_kb: 24350
archived: false
flags: ["unverified"]
risk_notes: "READMEの手順・対応環境を記載。実環境での動作や再現性は未確認。READMEによれば、複数マシン間でGPUメモリや単一モデルを統合する機能はなく、各エンジンとモデルの動作条件は個別に確認が必要。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/RealMarvelX/status/2121898874574922134"]
fetched_at: "2026-12-18T11:18:58.125243+00:00"
---

# NVIDIA Personal AI Router (PAIR)

## 出来ること

- 公式READMEによると、PAIRは同一ネットワーク上の対応マシンを検出し、対応する推論エンジンを管理して、Ollama互換・OpenAI互換・Anthropic Messages APIのローカルプロキシエンドポイントを提供する。独立した各リクエストを、エンジンとモデルの利用可否や現在の負荷に応じてノードへ振り分ける。複数マシンのGPUメモリを統合したり、単一モデルを分割したり、処理中のリクエストを複数ノードに分けたりはしない。

## 目的・背景

- 複数エージェントなど、ローカルで同時に発生する推論リクエストを複数ノードに振り分ける用途。READMEは、クライアント、モデル取得元、エンジン、ノードがすべてローカルの場合、プロンプトと応答はローカルネットワーク内にとどまる設計としている。

## 依存関係

- README記載の対応エンジンはOllama、LM Studio、llama.cpp、vLLM。vLLMはNVIDIA GPU搭載LinuxまたはApple Silicon macOSに対応すると記載。各エンジンやモデル固有のOS・GPU・ドライバー・メモリ要件はそれぞれの資料で確認する必要がある。

## 実行条件

- README記載のPAIR対応OSはWindows 11、Linux、macOS。x64とarm64に対応し、Windows on ARMは実験的。配布形式はWindows用exe、Linux用deb、macOS用dmg。エンジンとモデルの動作可否は各々の要件による。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのQuick start: GitHub ReleasesからOSに合うインストーラーを取得して導入し、PAIRを起動する。ノードカードのEngine settingsで推論エンジンをInstallし、Add modelからモデルを追加する。Settings → ServiceのTestで推論トラフィックを生成するか、README記載のOpenAI互換エンドポイントへcurlでリクエストを送る。別マシンを接続する場合はSettings → Clusterから招待し、表示される6桁PINを招待先で入力する。

## 変更履歴

- 2026-12-18: 初回登録
