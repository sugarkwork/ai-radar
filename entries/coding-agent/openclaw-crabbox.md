---
name: "Crabbox"
genre: "coding-agent"
url: "https://github.com/openclaw/crabbox"
repo: "openclaw/crabbox"
stars: 1584
forks: 227
open_issues: 59
size_kb: 104143
language: "Go"
created: "2026-04-30"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/0xMovez/status/2136121766472827077"]
fetched_at: "2026-12-25T02:09:13.787822+00:00"
---

# Crabbox

## 出来ること

- ローカルで編集を続けながら、クラウド、ローカルコンテナ、既存のマシンなどに作業ツリーを同期し、テストやビルドを実行する。READMEによると、未コミットの変更も同期でき、実行結果を端末へストリームする。準備済み環境の再利用や対話シェルへの接続にも対応する。利用可能な機能はプロバイダーによって異なる。

## 目的・背景

- 複数のエージェントが同時にテストを実行する際のCPU・メモリ・ポートの競合を減らし、依存関係を準備した環境を再利用することを目的とする。実行するコマンドや結果の解釈はエージェントまたは外部のハーネスが担当する。自律開発システム全体や月額費用の削減効果を保証する記述は確認できない。

## 依存関係

- ローカルコンテナではDockerまたはPodmanを起動し、git、ssh、ssh-keygen、rsyncをPATHに配置する。プロジェクト固有のランタイムと依存関係は別途用意する。初回起動ではイメージ取得や不足ツールの導入にネットワークが必要になる場合がある。

## 実行条件

- ローカルコンテナはクラウドアカウントやコーディネータへのログイン不要。クラウド利用時は選択したプロバイダーの認証情報、イメージ、ゲスト環境の準備が必要で、利用料金はプロバイダーから請求される。Linux、macOS、ネイティブWindows、WSL2の実行対象はプロバイダーごとに異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOS/LinuxではREADME記載の `brew install openclaw/tap/crabbox` で導入し、`crabbox --version` を確認する。DockerまたはPodmanを起動して信頼できるGitリポジトリに移動し、`crabbox doctor --provider local-container`、`crabbox run --provider local-container -- uname -a` を実行する。Node.jsの例では `crabbox run --provider local-container --local-container-image node:22-bookworm --shell 'npm ci && npm test'` を使う。再利用時は `crabbox warmup --provider local-container --slug dev-box` で準備し、`--id dev-box` を指定して実行する。終了時は `crabbox stop --provider local-container dev-box` で解放する。

## 変更履歴

- 2026-12-25: 初回登録
