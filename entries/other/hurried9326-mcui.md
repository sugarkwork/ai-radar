---
name: "MCUI"
genre: "other"
url: "https://github.com/hurried9326/mcui"
repo: "hurried9326/mcui"
license: "GPL-3.0"
stars: 28
language: "Go"
created: "2026-11-28"
updated: "2026-12-22"
forks: 10
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 2899
archived: false
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/KOF97AI/status/2135367619222143481"]
fetched_at: "2026-12-23T01:30:13.158225+00:00"
---

# MCUI

## 出来ること

- 公式 README は、Master と Agent による分散型の複数ノード管理パネルとして説明している。Agent は Master へ出方向の WebSocket 接続を行い、Yamux 多重化トンネルを構成する設計で、Agent 側に管理用の待受ポートを追加せずに NAT や制限されたファイアウォール環境で使えるとしている。Master は管理 API と Web UI を含む単一バイナリ、Agent は実行面の単一バイナリ。Xray-core、sing-box、Mieru、Tsubasa の各コアは Agent に同梱されず、管理者が必要に応じて導入する。

## 目的・背景

- 投稿者は、VPS、NAT 配下のサーバー、低スペック Alpine サーバーを個別に管理する際のパネル導入、管理ポート公開、設定同期の手間を課題として挙げ、MCUI をその用途に紹介している。これは投稿者の説明であり、運用上の安全性や利便性を独立に検証した結果ではない。

## 依存関係

- README によると、Master と Agent は CGO_ENABLED=0 の純 Go 静的ビルドで、ホストの glibc に依存しない。ノードのインストールには root 権限と curl または wget が必要。HTTPS 接続、公開 IP の検出、リモートのコア配布には利用可能なルート証明書（ca-certificates）が必要とされる。

## 実行条件

- README が掲げる CPU 対応は Linux amd64 と arm64。Master は Docker または主流の 64-bit Linux で動作し、Agent は systemd 環境、Alpine Linux の OpenRC 環境、またはサービス管理を自前で行う環境に対応すると記載されている。Agent の systemd 対応例には Debian、Ubuntu、RHEL 系などが挙げられている。

対応言語: 管理画面の言語として簡体字中国語と英語を切り替え可能と README に記載。製品機能の入力・出力言語については、この README 部分から確認できない。（出典: https://github.com/hurried9326/mcui）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式 README の主控インストール手順は、systemd を使用する Linux amd64 または arm64 サーバーで root として実行するもの。README の記載どおり、インストーラーを取得してから実行する。\n\n```bash\ncurl -fsSL https://raw.githubusercontent.com/hurried9326/mcui/master/scripts/install-master.sh -o /tmp/mcui-install.sh\nbash /tmp/mcui-install.sh install\n```\n\n対話式ウィザードでポート、証明書・リバースプロキシ方式などを選択できると README は説明している。Caddy または acme.sh による証明書設定では、公開ポートや DNS API 権限などの条件がある。実際の導入・動作はこの確認では行っていない。

## 変更履歴

- 2026-12-23: 初回登録
