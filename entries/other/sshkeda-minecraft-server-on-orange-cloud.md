---
name: "Minecraft Server on Orange Cloud"
genre: "other"
url: "https://github.com/sshkeda/minecraft-server-on-orange-cloud"
repo: "sshkeda/minecraft-server-on-orange-cloud"
license: "MIT"
stars: 460
language: "TypeScript"
created: "2026-11-21"
updated: "2026-11-21"
forks: 9
open_issues: 4
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 1436
archived: false
flags: ["unverified"]
risk_notes: "月額費用と起動時間はREADME記載の目安で、利用条件や実環境での結果は未確認。Spectrum routes to Workers と Alchemy はREADMEでbetaとされている。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RoundtableSpace/status/2124839128491573673"]
fetched_at: "2026-12-27T12:38:49.377678+00:00"
---

# Minecraft Server on Orange Cloud

## 出来ること

- READMEによると、Minecraft Java向けPaperサーバーをCloudflare上に配置し、Spectrum、Worker、Durable Object、コンテナを経由して接続する。10分間プレイヤーがいないとサーバーを停止し、次の接続で起動する構成。起動中は約5分ごとにワールドをR2へ保存し、起動時に復元する。ホワイトリスト、MinecraftのバージョンとPaperビルド、デプロイ先のstageを設定できる。

## 目的・背景

- READMEは、VPSのパッチ適用やポート転送なしでMinecraft Javaサーバーを運用する方法として説明している。固定費は月25〜30ドル、さらにコンテナ稼働時間に応じた費用がかかるという説明もある。費用と起動時間はREADMEに記載された目安で、独立検証済みの数値ではない。

## 依存関係

- Bun 1.4.4以降、Node.js 22.12以降、起動中のDockerが必要。Cloudflare Workers Paid、R2、workers.devサブドメイン、ProまたはBusinessプランのゾーン（またはSpectrum Enterprise）も必要とREADMEに記載されている。

## 実行条件

- README記載の対応環境はglibcを使うmacOSまたはLinux。WindowsとAlpineは非対応。利用者はMinecraft EULAに同意する必要がある。制約として、stageごとにワールドは1つで、コンソール・プラグイン・MODはなく、コンテナの12 GBディスクにワールドと圧縮コピーを収める必要がある。停止時に直近のR2保存以降のプレイ内容が失われる可能性がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `bun install --frozen-lockfile` を実行する。2. `bun scripts/setup-alchemy.ts` を実行し、OAuth、All Scopesを選んでCloudflareアカウントを認証する。3. `.env` に `MINECRAFT_EULA=true`、`MINECRAFT_SPECTRUM_HOST`、`MINECRAFT_PLAYERS` を設定する。4. `bun scripts/deploy.ts` を実行する。変更の適用前に確認があり、`--dry-run` でプレビューできる。5. Minecraft JavaのMultiplayerから設定したホスト名へ接続する。停止中なら起動に約30秒かかるというREADMEの説明がある。

## 変更履歴

- 2026-12-27: 初回登録
