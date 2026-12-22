---
name: "Pi Mobile"
genre: "coding-agent"
url: "https://github.com/offclocklabs/pi-mobile-app"
repo: "offclocklabs/pi-mobile-app"
license: "MIT"
stars: 8
language: "TypeScript"
created: "2026-12-17"
updated: "2026-12-18"
forks: 0
open_issues: 0
commits_30d: 59
commit_cadence: "daily"
commits_90d: 59
size_kb: 75271
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/TiagerBao/status/2134192596226572614"]
fetched_at: "2026-12-22T10:47:28.041877+00:00"
---

# Pi Mobile

## 出来ること

- Pi MobileのREADMEによると、ローカルで動くPi Coding Agentのセッションをスマートフォンから操作できる。PWAとAndroidアプリを提供し、LANまたはプライベートVPN経由で接続する。応答やツール呼び出しの確認、ダイアログへの応答、Git差分の確認、セッション再開、複数セッションの同時監視（最大3件）、複数コンピューターとのペアリングに対応すると説明されている。これらはREADMEに記載された機能で、独立した実機検証結果ではない。

## 目的・背景

- READMEでは、Piのローカルセッションをスマートフォンから扱い、LANまたはプライベートVPNで接続する構成を説明している。クラウド中継やテレメトリーを使わず、セッションやアップロードは自身のコンピューターに留まるというプライバシー上の説明もREADMEの記述。

## 依存関係

- README記載のクイックインストールにはNode.js 22以降とPiのインストールが必要。Piパッケージとして導入する場合、リポジトリのclone、build、npm installは不要と説明されている。

## 実行条件

- スマートフォンとハブを同じWi-Fiに接続するか、TailscaleなどのプライベートVPNで接続する。README記載の既定ポートは8787。AndroidではPWAからGitHub ReleasesのAPKをダウンロードできる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 22以降とPiを用意する。2. `pi install git:github.com/offclocklabs/pi-mobile-app` を実行する。3. プロジェクト内で `pi` を起動して `/mobile` を実行する。4. 表示されたQRコードをスマートフォンで読み取るか、表示URLを開き、ペアリングコードで接続する。READMEでは、Piの代わりに端末から `pi-mobile start` でハブを起動する手順も案内している。

## 変更履歴

- 2026-12-22: 初回登録
