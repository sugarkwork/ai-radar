---
name: "OmniSight QA"
genre: "agent-framework"
url: "https://github.com/itsbakr/OmniSight_QA"
flags: ["unverified"]
risk_notes: "READMEのQuick Startにあるclone先は「https://github.com/yourusername/ai-game-qa.git」で、確認対象のリポジトリURLと一致しません。README記載のベンチマーク値や検出効果は作者の主張で、独立した実測・動作確認は未確認です。 GitHub APIでライセンスを確認できていません。"
repo: "itsbakr/OmniSight_QA"
stars: 1
forks: 0
open_issues: 0
size_kb: 1444
language: "Python"
created: "2025-11-05"
updated: "2026-04-16"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/cutetoxicguy/status/2137624629678334336"]
fetched_at: "2026-12-29T03:49:36.203133+00:00"
---

# OmniSight QA

## 出来ること

- READMEによると、Unityゲームのスクリーンショットと空間テレメトリを使い、VLMエージェントがゲームを操作してQA情報を記録します。高速制御ループと非同期の推論ループを組み合わせ、softlock、無限ループ、衝突問題、難易度の急変などを報告対象として挙げています。セッション終了時にMarkdown・JSONレポートとヒートマップを出力すると説明されています。これらの機能・効果はREADME上の説明であり、独立検証はありません。

## 目的・背景

- READMEでは、固定ルールのボットに代えて、未知のゲームを視覚的に観察しながら操作・QAするフレームワークと説明されています。高速応答と履歴に基づく分析を分担させる設計です。

## 依存関係

- READMEのQuick StartではPython 3.10以上、Unity 2022.3以上のLTS、Python依存パッケージのrequirements.txtからのインストールを記載しています。APIキーはGroqがリアルタイムプレイに必要、AnthropicまたはOpenAIが深い推論に必要とされています。個別パッケージの依存一覧や各サービスの利用条件は、このREADME本文からは確認できません。

## 実行条件

- README記載の手順では、Python環境でVLM WebSocketサーバーを起動し、Unityプロジェクトを開いてBDIAgentClientのVlm Primary Modeを有効にし、接続先をws://localhost:5001に設定してPlayします。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内は、Python仮想環境を作成してrequirements.txtをインストールし、.envにAPIキーを設定、scripts/vlm_websocket_server.pyを起動した後、Unity側でBDIAgentClientを設定して実行する流れです。ただし、READMEのcloneコマンドは確認対象のリポジトリと異なるプレースホルダーURLを指しているため、そのままでは取得先を特定できません。

## 変更履歴

- 2026-12-29: 初回登録
