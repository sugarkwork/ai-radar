---
name: "Stremio Web"
genre: "other"
url: "https://github.com/Stremio/stremio-web"
repo: "Stremio/stremio-web"
license: "GPL-2.0"
stars: 16012
language: "TypeScript"
created: "2018-06-04"
updated: "2026-12-24"
forks: 1934
open_issues: 57
commits_30d: 94
commit_cadence: "daily"
commits_90d: 100
size_kb: 2178271
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はMITライセンスと述べているが、対象リポジトリのREADMEはGPL-2.0と明記している。 投稿にあるTorrentioでの4K HDR再生、登録・購読不要、中央サーバー不使用という説明は、このリポジトリのREADMEでは確認できない。READMEはStremio APIとの接続と、ライブラリ・視聴継続情報のアカウント間同期を説明している。Torrentioや再生条件の詳細は未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Manorgw/status/2132592466172010815"]
fetched_at: "2026-12-26T12:56:06.829581+00:00"
---

# Stremio Web

## 出来ること

- 公式READMEによると、アドオンが提供するカタログの表示、アドオンまたはローカル字幕の利用と字幕スタイル調整、Chromecast再生、マウスを使わない再生操作、PWAとしてのインストールに対応する。ライブラリと視聴継続情報はStremioアカウントを通じてデバイス間で同期される。Torrentio、4K HDR、字幕の自動取得条件はREADMEで確認できない。

## 目的・背景

- Stremioの公式Web UI。READMEでは、UIが状態を表示し、Rust製のstremio-coreをWebAssemblyとしてWeb Worker上で動かして状態計算を行い、再生はstremio-videoを通す構成と説明している。

## 依存関係

- ローカル開発にはNode.js 22以降とpnpm 11以降が必要とREADMEに記載。UIはReactアプリで、stremio-core、Stremio API、アドオン、stremio-videoと連携する。

## 実行条件

- README記載の手順は `pnpm install` の後に `pnpm start`。Dockerでは `docker build -t stremio-web .`、続けて `docker run -p 8080:8080 stremio-web`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22以降とpnpm 11以降を用意し、リポジトリで `pnpm install`、`pnpm start` を実行する。READMEは開発サーバーのURLを示しているが、ここでは取得済み本文でそのURLが省略されている。

## 変更履歴

- 2026-12-26: 初回登録
