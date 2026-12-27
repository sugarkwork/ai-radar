---
name: "HyperAgents"
genre: "agent-framework"
url: "https://github.com/facebookresearch/HyperAgents"
repo: "facebookresearch/HyperAgents"
license: "unknown"
stars: 3010
language: "Python"
created: "2026-03-19"
updated: "2026-07-31"
forks: 384
open_issues: 29
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 16194
archived: false
flags: ["low-quality", "unverified"]
risk_notes: "README自身が、モデル生成コードは能力やアラインメントの限界により破壊的に振る舞う可能性があると警告しています。 READMEはモデル生成コードを実行すると説明し、安全上のリスクを警告しています。利用時の安全性は未確認です。READMEのライセンスバッジはCC BY-NC-SA 4.0を示していますが、LICENSE.md本文は今回の資料に含まれていないため、利用条件の詳細は未確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2131904386225860915"]
fetched_at: "2026-12-27T08:17:40.807257+00:00"
---

# HyperAgents

## 出来ること

- READMEでは、自己参照型・自己改善エージェントが計算可能なタスクを最適化するプロジェクトと説明されています。`generate_loop.py --domains <domain>`で指定ドメインのループを実行し、出力は既定で`outputs/`に保存されます。性能向上などの効果はREADMEから独立に検証されていません。

## 目的・背景

- エージェントがタスクを実行するだけでなく、自らの改善を反復する仕組みを扱うリポジトリです。READMEは、基盤モデル利用コード、ドメイン別コード、共通ユーティリティ、メタエージェントおよびタスクエージェントを含む構成を示しています。

## 依存関係

- READMEのセットアップ手順ではPython 3.12、`requirements.txt`、`requirements_dev.txt`、Graphviz関連パッケージ等を使います。OpenAI、Anthropic、GeminiのAPIキーを`.env`に設定する例があります。依存パッケージの具体的な版や各APIの利用条件は、今回のREADME本文だけでは確認できません。

## 実行条件

- README記載の例はFedora系の`dnf`によるOSパッケージ導入を含みます。Python 3.12の仮想環境を作り、依存関係をインストールして`bash ./setup_initial.sh`を実行した後、`python generate_loop.py --domains <domain>`を起動します。Dockerイメージのビルド例もあります。READMEはOS全般の対応範囲を明記していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `.env`に必要なAPIキーを設定します。
2. README記載のシステムパッケージを導入し、Python 3.12の仮想環境を作成します。
3. `pip install -r requirements.txt`と`pip install -r requirements_dev.txt`を実行します。
4. `bash ./setup_initial.sh`を実行します。
5. `python generate_loop.py --domains <domain>`で起動します。
READMEはモデル生成コードの実行に伴う安全リスクを警告しています。

## 変更履歴

- 2026-12-27: 初回登録
