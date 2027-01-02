---
name: "compound-memory"
genre: "coding-agent"
url: "https://github.com/Protocol-zero-0/compound-memory"
repo: "Protocol-zero-0/compound-memory"
license: "MIT"
stars: 339
language: "Python"
created: "2026-09-22"
updated: "2026-11-25"
forks: 6
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 2094
archived: false
flags: ["unverified"]
risk_notes: "モデル呼び出しに伴う費用が発生し得ます。READMEでは既定で1晩あたり最大20セッションを処理し、既定モデルをClaude Opusと説明しています。記載された各環境での動作確認や性能評価は、独立した実測としては確認していません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/Ryrenz/status/2129879856468947158"]
fetched_at: "2027-01-02T12:35:30.529314+00:00"
---

# compound-memory

## 出来ること

- Claude Code、Codex CLI、DeepSeek Harness、Antigravity CLIのセッションログを読み、記憶を抽出してスナップショットを作成し、セッション開始時に注入する構成をREADMEが説明しています。`cm recall`による記憶検索、ローカル・GitHub・Feishuへの共有先設定、評価用の質問セット作成も案内されています。READMEのサポート表は各ハーネスの対応状況を記載していますが、DeepSeek Harnessのプラグイン連携には別途注意書きがあります。

## 目的・背景

- 新しいチャットやツール、マシンをまたいで過去の会話から得た記憶を利用するための、コーディングエージェント向け長期記憶ツールです。READMEは、セッションログをローカルで読み、共有に適切と判断された記憶だけを選別して共有層へ出す設計を説明しています。

## 依存関係

- READMEによるとPython 3.9以上が必要で、Python依存関係は0と表示されています。既定ではログイン済みの`claude` CLIをモデル呼び出しに使います。代わりに`llm.backend: openai`と`base_url`、`api_key_env`を設定し、OpenAI互換エンドポイントを使う方法も記載されています。

## 実行条件

- README記載の対応対象はClaude Code、Codex CLI、DeepSeek Harness、Antigravity CLIです。各ハーネスのログ保存場所とセッション開始時の注入方法はサポート表を参照してください。インストール時に一度記憶抽出を実行し、既定では毎晩最大20セッションを処理します。ログ読み取りや設定ファイルへの注入が行われるため、READMEはインストール前にその点を確認するよう案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、`git clone https://github.com/Protocol-zero-0/compound-memory.git ~/compound-memory`、`cd ~/compound-memory && bash install.sh`です。非対話インストールには`bash install.sh --name Alex --yes`、ファイル配置だけ行う場合は`bash install.sh --no-cron --no-inject`を示しています。インストール前に`cm distill --dry`で処理対象を確認する方法も案内されています。

## 変更履歴

- 2027-01-02: 初回登録
