---
name: "Safari SDK: Gemini Robotics models向けSDK"
genre: "agent-framework"
url: "https://github.com/google-deepmind/gemini-robotics-sdk"
repo: "google-deepmind/gemini-robotics-sdk"
license: "Apache-2.0"
stars: 659
language: "Python"
created: "2025-06-18"
updated: "2026-12-02"
forks: 69
open_issues: 23
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 2
size_kb: 1496
archived: false
flags: ["unverified"]
risk_notes: "READMEは「This is not an officially supported Google product」と明記しています。多くの機能はGemini Robotics Trusted Tester Programへの参加が必要ですが、各機能の具体的な利用条件はREADMEだけでは特定できません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/RealMarvelX/status/2137285248333557829"]
fetched_at: "2026-12-28T09:48:01.057273+00:00"
---

# Safari SDK: Gemini Robotics models向けSDK

## 出来ること

- Gemini Roboticsモデルのサービング、ロボット実機やシミュレーションでの評価、データのアップロード、ファインチューニング、学習済みチェックポイントの取得に対応するとREADMEにあります。`flywheel-cli`には学習、サービング、ジョブ一覧、データ統計、成果物ダウンロード、データアップロードなどのコマンドが記載されています。エージェント用フレームワークには、Gemini Live API連携、ロボット制御用インターフェース、ツール群、非同期イベントバスがあります。

## 目的・背景

- Gemini Roboticsモデルを利用するためのライフサイクルツール群を提供するPythonパッケージです。READMEは、Gemini Roboticsモデルシリーズ全体のサポートを目指すと説明し、Trusted TesterはSDK v2.4.1からGemini Robotics On Deviceモデルを利用できるとしています。

## 依存関係

- READMEでは依存パッケージと許容バージョン範囲は`pyproject.toml`に、固定バージョンとハッシュは`requirements.txt`に記載されると説明しています。実際の依存一覧はこの入力資料には含まれていません。

## 実行条件

- PythonのpipパッケージとしてPyPIまたはソースからインストールできます。READMEは依存関係を仮想環境へ先にインストールする方法を推奨しています。多くの機能はGemini Robotics Trusted Tester Programへの参加が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに示されたインストール手順は、依存関係を入れる場合は`pip install -r requirements.txt`、PyPIからは`pip install safari-sdk`、ソースからは`pip install -e .[dev]`です。インストール後のCLI形式は`flywheel-cli <command> [--flags] [--flags]`です。Alohaエージェントの実行例として`python examples/aloha/agent/run.py --agent_name=simple_agent`が載っています。

## 変更履歴

- 2026-12-28: 初回登録
