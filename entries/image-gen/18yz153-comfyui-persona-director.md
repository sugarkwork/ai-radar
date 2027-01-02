---
name: "ComfyUI-Persona-Director"
genre: "image-gen"
url: "https://github.com/18yz153/ComfyUI-Persona-Director"
repo: "18yz153/ComfyUI-Persona-Director"
license: "Apache-2.0"
stars: 30
language: "Python"
created: "2026-01-05"
updated: "2027-01-01"
forks: 6
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 4064
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/aiaicreate/status/2126482685149565175"]
fetched_at: "2027-01-02T02:08:04.010632+00:00"
---

# ComfyUI-Persona-Director

## 出来ること

- ComfyUI用の2種類のカスタムノードを提供する。AI Director (Tags) はSDXL・Pony向けのタグ出力、AI Director (NL / DiT) はAnima・FLUX・SD3など自然言語形式を使うモデル向けの出力を扱う。READMEでは、キャラクターの識別情報、服装、動作、場所などをJSON状態のフィールドとして管理し、指示に応じて状態を更新する仕組みと説明されている。状態はJSONに保存できる。これらの一貫性や精度に関する効果は作者の説明であり、独立した動作検証結果ではない。

## 目的・背景

- READMEによると、プロンプトを変更した際にキャラクター全体が変わる問題への対処として、設定可能な状態管理と、変更対象のフィールドだけを更新する方式を採用している。モデルがツール呼び出しに対応する場合はfunction callingを使い、対応が弱いモデルではJSON echo方式へ切り替えられると説明されている。

## 依存関係

- 手動導入手順では `pip install openai` を実行する。READMEはOpenAI互換プロトコルのAPIエンドポイントを設定する方式を説明し、OpenAI、Google GeminiのOpenAI互換エンドポイント、OpenRouter等の互換エンドポイント、LM Studio、Ollama、vLLMを例示している。利用するAPI提供元やモデルごとの追加条件はREADMEだけでは確定しない。

## 実行条件

- ComfyUIのcustom_nodesディレクトリへ導入し、ComfyUIを再起動する。API接続を使う場合は `config.json` に `api_url`、`api_key`、`model_name` を設定する。ローカルエンドポイントを使う場合は、自然言語モデル向けに `nl.json` プロファイルを指定する手順も記載されている。対応OSや必要なPython・ComfyUIのバージョンはREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI Managerで「Persona Director」または「ComfyUI-Persona-Director」を検索してInstallし、ComfyUIを再起動する。手動の場合は `ComfyUI/custom_nodes` でリポジトリをcloneし、`pip install openai` を実行して再起動する。ノードを一度実行して生成される `config.json` にAPI接続情報を記入する。ノードでキャラクター作成の指示を入力し、続けてポーズや場面変更を指示する。function callingに対応しないモデルでは `tool_mode` を `json_only` に設定する。

## 変更履歴

- 2027-01-02: 初回登録
