---
name: "LLM-NPC-Agents"
genre: "agent-framework"
url: "https://github.com/lschiweck/LLM-NPC-Agents"
repo: "lschiweck/LLM-NPC-Agents"
license: "Apache-2.0"
stars: 12
language: "Python"
created: "2025-12-09"
updated: "2026-09-04"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 33029
archived: false
flags: ["unverified"]
risk_notes: "READMEは「Early Release」「under active development」と記載する一方、取得済みリポジトリ指標では2026-09-25から12-24までのコミットが0件。READMEの開発状況表記が現在も当てはまるかは未確認。READMEに示された研究評価・効果も独立に検証していない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2135963684535140449"]
fetched_at: "2026-12-24T11:27:34.266544+00:00"
---

# LLM-NPC-Agents

## 出来ること

- 公式READMEによると、Python/FastAPIの音声バックエンドとUnityクライアントを組み合わせ、プレイヤーとNPCの音声対話、NPC同士の短い会話、ゲーム状態に応じたコンテキスト注入を扱う。キャラクターごとの人格・知識・役割や、会話の起動・相手指定も構成できると説明されている。プレイヤーが話し始めた際の自律会話の生成・再生キャンセルも、READMEが説明する機能。

## 目的・背景

- READMEは、プレイヤーの発話がない間もNPC間の会話を進め、ゲームマネージャーが物語の状況に応じた指示をNPCへ渡せる仕組みとして紹介している。README記載の研究では、VRの探索的比較でscene-autonomy指標に差があった一方、social presence、animacy、anthropomorphismでは条件差が検出されなかったと報告されている。これはREADMEに記載された著者側の研究報告であり、独立に確認した結果ではない。

## 依存関係

- READMEに記載された構成要素は、Python/FastAPIバックエンド、Unity/C#クライアント、RealtimeSTT、Ollama、KokoroまたはCoquiの音声合成。READMEはクラウドAPIも任意で使えるとするが、既定ではローカル処理を想定している。必要なパッケージの全一覧やバージョンは、ここで確認できたREADME情報からは特定できない。

## 実行条件

- READMEはローカル実行を想定し、音声認識・LLM推論・音声合成をマシン上で処理でき、既定でクラウドAPIは不要と説明している。Unity連携スクリプトが含まれ、WebSocket構成は任意のプラットフォームで利用できるとの記載がある。具体的なOS、最低ハードウェア要件、依存バージョンは確認できたREADME情報に記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの導入案内に沿って、Conda環境またはDockerでバックエンドを準備し、必要に応じてOllamaを設定してサーバーを起動する。Unity側ではクライアントの前提条件を満たし、付属スクリプトをシーンとNPCへ設定する。キャラクター設定、プロンプト、Game Managerの指示は用途に合わせて調整する必要があるとREADMEは説明している。

## 変更履歴

- 2026-12-24: 初回登録
