---
name: "Aider"
genre: "coding-agent"
url: "https://github.com/Aider-AI/aider"
repo: "Aider-AI/aider"
license: "Apache-2.0"
stars: 50286
language: "Python"
created: "2023-05-09"
updated: "2026-05-22"
forks: 5196
open_issues: 1999
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 140356
archived: false
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/abir35627/status/2126641124035244235"]
fetched_at: "2026-11-28T17:35:28.541648+00:00"
---

# Aider

## 出来ること

- READMEによると、Aiderはターミナル上でLLMとペアプログラミングし、新規プロジェクトの開始や既存コードベースの開発を支援する。コードベースのマップ作成、Git連携による変更のコミット、IDE内での利用、画像・Webページのチャットへの追加、音声での指示、変更後のlint・テスト実行に対応すると説明されている。

## 目的・背景

- READMEでは、コード全体のマップを作って大きなプロジェクトでの作業に役立てることや、慣れたGitツールでAIによる変更の差分確認・管理・取り消しをできることを紹介している。

## 依存関係

- READMEの導入例ではPythonのpipを使ってaider-installを導入する。LLM接続には対応プロバイダーのAPIキーを指定する例がある。任意のモデルやローカルモデルへの接続も可能とREADMEは説明している。個別の依存パッケージや必要バージョンはこのREADME抜粋では確認できない。

## 実行条件

- READMEの例ではPython環境でインストールし、作業対象のコードベースへ移動して起動する。例示されたDeepSeek、Claude、OpenAIのモデルを使う場合は、それぞれのAPIキーを指定する。

対応言語: プログラミング言語の対応としてPython、JavaScript、Rust、Ruby、Go、C++、PHP、HTML、CSSなど100以上とREADMEは説明。これは利用者が入力・出力する自然言語の対応範囲を示す情報ではない。（出典: https://github.com/Aider-AI/aider）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例：`python -m pip install aider-install`、`aider-install`を実行し、作業対象のディレクトリへ移動して、`aider --model deepseek --api-key deepseek=<key>`のようにモデルとAPIキーを指定して起動する。

## 変更履歴

- 2026-12-04: 初回登録
