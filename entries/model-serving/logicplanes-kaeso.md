---
name: "Kaeso"
genre: "model-serving"
url: "https://github.com/logicplanes/kaeso"
repo: "logicplanes/kaeso"
license: "MIT"
stars: 109
language: "Rust"
created: "2026-10-16"
updated: "2026-12-28"
forks: 8
open_issues: 5
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 125857
archived: false
flags: ["unverified"]
risk_notes: "READMEにある性能比較は作者が実施したベンチマークとして紹介されており、独立実測ではない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/jaywcjlove/status/2137367977553227995"]
fetched_at: "2026-12-28T03:04:04.030302+00:00"
---

# Kaeso

## 出来ること

- READMEでは、Kaesoをセルフホスト型AIゲートウェイとして説明し、52のプロバイダーと自前のvLLM、Ollama、LM Studio、llama.cppを単一のAPIから利用できるとしている。OpenAI、Anthropic、Gemini、ElevenLabsのSDKを使い、プロバイダーごとの形式変換を行う。ルートのフォールバック、再試行、重み付け分割、キー共有、組織・プロジェクト・メンバー・キー単位の予算、秘密情報や個人データのマスキング、リクエストログ、SSO、SCIM、ロール、監査ログ、MCPポータル、評価機能もREADMEに記載されている。

## 目的・背景

- 異なるAIサービスごとに接続設定を分けず、Kaesoを介して共通のAPIで管理・利用するためのゲートウェイとして紹介されている。

## 依存関係

- README記載のLinuxでの導入方法ではDockerを使い、PostgreSQL、ClickHouse、Valkeyとともに起動する。

## 実行条件

- READMEによると、Dockerが使えるLinuxサーバーまたはコンピューターで導入できる。KaesoのAPIを利用するには、導入後にプロバイダーを設定し、KaesoのAPIキーを使う例が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、Linux環境で `curl -fsSL https://kaeso.app/install.sh | sh` を実行して導入する。起動後に表示されるリンクから最初のユーザーを作成し、プロバイダーを設定する。OpenAI SDKの例では `OpenAI(base_url="https://kaeso.example.com/v1", api_key=...)` のようにKaesoのURLとAPIキーを指定して呼び出す。

## 変更履歴

- 2026-12-28: 初回登録
