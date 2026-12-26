---
name: "LLM for Unity（LLMUnity）"
genre: "agent-framework"
url: "https://github.com/undreamai/LLMUnity"
repo: "undreamai/LLMUnity"
license: "Apache-2.0"
stars: 1753
language: "C#"
created: "2023-12-27"
updated: "2026-04-29"
forks: 197
open_issues: 28
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 22720
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるQwen3-4B GGUFの具体的な推奨、モデル自体のApache-2.0適用、複数NPCでのモデル共有方法は、確認したREADMEでは確認できない。モデルの利用条件は個別確認が必要。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Maxdkhye/status/2136426661298204849"]
fetched_at: "2026-12-26T02:31:32.671009+00:00"
---

# LLM for Unity（LLMUnity）

## 出来ること

- UnityにLLMを組み込み、LLMAgentを通じたキャラクターとの会話を実装できる。READMEはローカル実行、インターネット接続なしでの利用、RAGによるデータ検索も機能として説明している。

## 目的・背景

- Unityゲーム内でプレイヤーと対話するLLMキャラクターを作るためのパッケージ。オフライン実行やRAGなどの効果はREADMEに記載された作者側の説明であり、この候補の独立した実機検証結果ではない。

## 依存関係

- READMEによるとLLMバックエンドのLlamaLibはllama.cppを基盤とする。モデルは既定モデルをダウンロードするか、GGUF形式のモデルを読み込む手順が記載されている。

## 実行条件

- READMEはUnity 2021 LTS、2022 LTS、2023、Unity 6でテストしたと記載。PC、モバイル、VRを対象として掲げている。モバイルでは1〜2B程度までのモデルを推奨し、大きいモデルはハードウェア制約で通常動作しない場合があるとの説明がある。AndroidではIL2CPPとARM64の指定が必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- UnityのPackage Managerで「Add package from git URL」を選び、`https://github.com/undreamai/LLMUnity.git`を追加する。空のGameObjectにLLMコンポーネントを加え、既定モデルをダウンロードするかGGUFモデルを読み込む。別のGameObjectにLLMAgentを加え、System Promptを設定する。スクリプトから`llmAgent.Chat(...)`を呼び出して応答を扱う。

## 変更履歴

- 2026-12-26: 初回登録
