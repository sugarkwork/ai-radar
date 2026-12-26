---
name: "WinBoat"
genre: "other"
url: "https://github.com/winboat-org/winboat"
repo: "winboat-org/winboat"
license: "MIT"
stars: 23636
language: "TypeScript"
created: "2025-04-04"
updated: "2026-10-04"
forks: 785
open_issues: 344
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 17356
archived: false
flags: ["unverified"]
risk_notes: "READMEはベータ版で不具合が起こり得ると説明している。Docker Desktopは非対応。投稿にある「タスクバーへ固定」はREADMEで確認できなかったため、掲載情報として採用していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/bkdgiffug/status/2123993555710759159"]
fetched_at: "2026-12-26T08:22:21.933988+00:00"
---

# WinBoat

## 出来ること

- READMEによると、WindowsをDockerまたはPodmanコンテナ内のVMとして実行し、FreeRDPとWindows RemoteAppプロトコルを使って個別アプリをLinuxのウィンドウとして表示する。完全なWindowsデスクトップにもアクセスでき、ホームディレクトリをWindows側にマウントしてファイル共有できる。

## 目的・背景

- LinuxデスクトップからWindowsアプリを利用するためのアプリ。READMEはベータ版とし、試用時に不具合やトラブルシューティングが必要になる場合があると説明している。

## 依存関係

- コンテナ実行環境としてDockerまたはPodmanが必要。Docker利用時はDocker Compose v2とdockerグループ設定が必要で、Docker Desktopは非対応。Podman利用時はPodman Composeが必要で、Debian/Ubuntu系ではPodman 4.x以上を推奨。リモートデスクトップ接続にはサウンド対応のFreeRDP 3.xが必要。

## 実行条件

- README記載の前提条件は、RAM 4 GB以上、CPU 2スレッド以上、インストール先ドライブに空き容量32 GB以上、BIOS/UEFIでKVMが有効であること。配布形式はAppImage、展開済みファイル、.deb、.rpm、Nixpkgs。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのビルド手順: BunとGoを用意し、公式リポジトリをcloneして `bun i` を実行後、`bun run build:linux-gs` を実行する。ビルド成果物は `dist` にAppImageと展開済み形式で生成される。通常利用ではGitHub ReleasesからLinux向けビルドを入手できる。

## 変更履歴

- 2026-12-26: 初回登録
