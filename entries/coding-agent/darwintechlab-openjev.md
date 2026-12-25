---
name: "OpenJev for OpenCode"
genre: "coding-agent"
url: "https://github.com/darwintechlab/openjev"
flags: ["unverified"]
risk_notes: "精度・速度・費用の数値はREADME記載の作者側テストによる。精度評価は作者作成の115件の小規模データセットで、独立した再現確認はない。"
repo: "darwintechlab/openjev"
stars: 14
forks: 1
open_issues: 1
size_kb: 167
language: "JavaScript"
created: "2026-09-24"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2133193140974538816"]
fetched_at: "2026-12-25T23:29:16.647779+00:00"
---

# OpenJev for OpenCode

## 出来ること

- OpenCode V2の`permission.evaluate`で権限要求を評価し、設定された操作について自動許可・エスカレーション・既定の効果維持を行う。モデル振り分けは`experimental.model.resolve`で任意に有効化でき、同一プロバイダー内でfast/capableモデルへの振り分け、または不確実な場合の現状維持を行う。判定状態は生データではなくハッシュとして監査ログに記録する。`jev_choice`、`jev_noul`、`jev_score`、`jev_ask`などのツールも提供する。

## 目的・背景

- READMEでは、エージェントが実行・許可・モデル選択などの小さな判断を行う前に、ハーネス内の意思決定フックで判定する仕組みとして説明されている。不確実な場合はエスカレーションし、権限判定では安全側に倒す設定を含む。

## 依存関係

- README記載の条件はNode.js 20以上、OpenCode V2（2.x）、`@opencode/plugin` 2.x以上。既定のnativeバックエンドはOpenCodeの意思決定APIと接続済みOpenCodeアカウントを使う。customバックエンドにはセルフホストSystem Oneエンドポイント、consoleバックエンドには`OPENCODE_API_KEY`が必要。

## 実行条件

- READMEはMIT、Node.js 20以上、OpenCode V2を掲げている。意思決定APIはOpenCodeの`ctx.experimental.generate`配下で、リリース間で形が変わる可能性があるとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `opencode.json`または`opencode.jsonc`の`plugins`に`"opencode-openjev"`を追加する。サーバーログでdecision engine readyの表示を確認するか、セッションで`jev_doctor`を実行する。モデル振り分けやガード範囲は同ファイルの`plugins[].options`で任意設定できる。

## 変更履歴

- 2026-12-25: 初回登録
