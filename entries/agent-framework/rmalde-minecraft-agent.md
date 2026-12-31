---
name: "Astra and JEV Minecraft agent"
genre: "agent-framework"
url: "https://github.com/rmalde/minecraft-agent"
repo: "rmalde/minecraft-agent"
license: "unknown"
stars: 616
language: "JavaScript"
created: "2026-09-20"
updated: "2026-09-20"
forks: 65
open_issues: 4
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 698
archived: false
flags: ["unverified"]
risk_notes: "The native renderer and launch scripts were developed on macOS, and paths and local server settings need configuration on other machines. Model calls require available OpenRouter credit and Google Secret Manager setup. The repository reports the run result and checks, but this review has not independently reproduced them. No license is identified in the supplied repository metadata or README. GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/GitTrend0x/status/2138628996002726078"]
fetched_at: "2026-12-31T17:08:34.507233+00:00"
---

# Astra and JEV Minecraft agent

## 出来ること

- Minecraft Java 1.16.5のサバイバル環境で、Astraが目標や移動地点を計画し、JEVが観測されたゲーム状態から次の行動を選ぶエージェントを提供する。READMEは、Mineflayerが移動経路探索とゲームプロトコルを扱い、行動が通常のプレイヤープロトコルで送られると説明している。作者は最新の記録でエンダードラゴン撃破まで8分43.300秒、JEVの判断131回、Astraの呼び出し35回と報告している。

## 目的・背景

- モデルに自由なキー入力をさせるのではなく、構造化されたゲーム状態をもとに、計画役と行動選択役を分ける設計。READMEによると、既知のシード座標を与え、読み込み済みチャンク内のブロック情報を利用する。記録用のシードと経路は高速走行向けに選ばれたもので、最も簡単なシードの証明ではないと作者は記している。

## 依存関係

- README記載の構成はMinecraft Java 1.16.5公式クライアント、公式バニラサーバー、Mineflayer、Node.js、Pythonによるネイティブクライアントの起動、Google Secret Manager経由のモデル認証。モデル呼び出しにはOpenRouterの利用可能なクレジットが必要。ネイティブ表示・録画まわりはmacOSで開発され、他環境ではパスやローカルサーバー設定が必要とされている。

## 実行条件

- READMEでは`npm install`後に互換Javaランタイムでサーバーを起動し、未使用のワールド名と新しいログ名を設定してエージェントを起動する手順を案内している。ネイティブクライアント利用時は依存関係のインストールとビルドも必要。Googleアプリケーションのデフォルト認証でSecret Managerへアクセスできるようにし、モデル用の参照先を自分の環境に合わせて設定する。新しいログディレクトリを作るだけではワールドは初期化されない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に沿って、依存関係を導入し、サーバーのワールド名を未使用名に設定して起動する。`optimization/nether/freeze-run.mjs NEW_RUN`で実行前の準備を行い、`PLANNER_MODEL=openai/gpt-6-astra RUN_ID=NEW_RUN NATIVE_VIEW=1 WAIT_NATIVE=1 NATIVE_RECORD=1 node nether-agent.mjs`でエージェントを開始する。ネイティブ表示を使う場合は、ローカルミラーがポート25578で待受けた後に`python3 native-client/launch.py`を起動する。モデル認証と環境固有のパス設定が必要。

## 変更履歴

- 2026-12-31: 初回登録
