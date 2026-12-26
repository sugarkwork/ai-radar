---
name: "nnInteractive Agent"
genre: "mcp-server"
url: "https://github.com/MIC-DKFZ/nninteractive-agent"
repo: "MIC-DKFZ/nninteractive-agent"
license: "Apache-2.0"
stars: 115
language: "Python"
created: "2026-10-19"
updated: "2026-12-17"
forks: 14
open_issues: 3
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 13
size_kb: 8979
archived: false
flags: ["unverified"]
risk_notes: "README記載のベンチマーク値（14画像で平均Dice 0.81〜0.85、約4分/画像）は作者側の報告。添付READMEだけではベンチマーク手順・条件の詳細や独立した再現確認はできない。README末尾が途中で切れているため、後半の記述は未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2132334435370770530"]
fetched_at: "2026-12-26T19:25:57.451864+00:00"
---

# nnInteractive Agent

## 出来ること

- 自然言語でセグメント対象を指定すると、エージェントがnnInteractiveにscribbleを与え、3D結果を確認して修正する。CT、MRI、顕微鏡画像、電子顕微鏡画像、写真を対象としてREADMEに記載。MCPサーバーと、作業手順・修正方法・検証方法を教えるskillを提供し、任意でブラウザー上のWebデモも利用できる。入力形式はNIfTI、NRRD、MHA、TIFFスタック、PNG/JPG、NPY。出力はオブジェクトごとのIDを持つinstance mapと、名前・メモを含むobjects.json。

## 目的・背景

- nnInteractiveをAIエージェントから利用し、自然言語の指示に基づいて3D画像の構造を注釈するためのツール。READMEでは、エージェントがscribbleを作成し、3D結果を見て修正する流れを説明している。ベンチマーク値はREADMEに記載された作者側の報告で、独立実測としては確認していない。

## 依存関係

- Python 3.10以上。ローカル推論用の`[local]` extraはPyTorchとnnU-Netを追加し、Webデモ用の`[web]` extraはFastAPIとClaude Agent SDKを追加する。nnInteractiveサーバーを使う場合はtorch-freeのクライアントを利用できる。

## 実行条件

- ローカル推論ではNVIDIA GPUと約10 GBのメモリを推奨（小さい対象はより少ないメモリでも動作する場合がある）。CPUでも動くが、READMEでは各promptに時間がかかると説明。別マシン上のnninteractive-serverを利用する構成もある。エージェントにはツール結果内の画像を認識でき、ツール呼び出しに対応するモデルが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Python 3.10以上の環境に`pip install "nninteractive-agent[local] @ git+https://github.com/MIC-DKFZ/nninteractive-agent"`で導入する。2. Claude CodeまたはCodexをインストールしてログインし、`nninteractive-agent setup claude`または`nninteractive-agent setup codex`を実行する。3. 出力先にしたいディレクトリでエージェントを起動し、画像ファイルと対象を自然言語で指定する。ローカル推論ではsetupがPyTorch/GPUを確認して重みを取得する。

## 変更履歴

- 2026-12-26: 初回登録
