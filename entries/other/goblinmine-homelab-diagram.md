---
name: "homelab-diagram"
genre: "other"
url: "https://github.com/Goblinmine/homelab-diagram"
repo: "Goblinmine/homelab-diagram"
license: "MIT"
stars: 3435
language: "C#"
created: "2026-11-07"
updated: "2026-12-21"
forks: 283
open_issues: 17
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 10225
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RoundtableSpace/status/2135099235099898144"]
fetched_at: "2026-12-22T02:15:58.112981+00:00"
---

# homelab-diagram

## 出来ること

- ホームラボのネットワーク図を作成・編集するツールです。スイッチのポート、ネットワーク、VLAN、リンク速度などを図に反映でき、VMやコンテナ、アプリ、ストレージ、拠点なども記録できます。手作業で作成するほか、AIにプロジェクトファイルを書かせる方法や、既存のinventory.yaml・CSV・JSONから取り込む方法がREADMEに案内されています。

## 目的・背景

- ホームラボ全体の機器・ネットワーク構成を図とインベントリで整理する用途です。READMEでは早期プレビュー版とされています。

## 依存関係

- ブラウザー版はインストール不要と説明されています。Docker版はDockerホストが必要です。ソースから実行する場合は.NET 11 SDKが必要です。

## 実行条件

- ブラウザー版はChromeまたはEdge 137、Firefox 131、Safari 18.4（iOS/iPadOS 18.4）以降が必要とREADMEに記載されています。デスクトップ配布物はWindows x64、macOS arm64/x64、Linux x64/arm64向けの起動手順が掲載されています。Dockerイメージはlinux/amd64とlinux/arm64向けです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Dockerでは公式READMEの例として `docker run -d --name homelab-diagram -p 8080:8080 --restart unless-stopped ghcr.io/goblinmine/homelab-diagram:latest` を実行し、`http://<your-server>:8080` を開きます。ソースからは.NET 11 SDKを用意し、README記載の `git clone https://github.com/Goblinmine/homelab-diagram.git`、`cd homelab-diagram`、`dotnet run --project src/HomelabDiagram.Server` の順で起動します。

## 変更履歴

- 2026-12-22: 初回登録
