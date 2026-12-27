---
name: "Calcite"
genre: "other"
url: "https://github.com/ellipog/calcite"
repo: "ellipog/calcite"
license: "MIT"
stars: 419
language: "unknown"
created: "2026-10-26"
updated: "2026-12-27"
forks: 23
open_issues: 21
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 651084
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Ryrenz/status/2131661836688777717"]
fetched_at: "2026-12-27T11:28:27.062468+00:00"
---

# Calcite

## 出来ること

- Minecraft: Java Edition 26.4.1向けのサーバー実装。READMEは、バニラと同じワールド形式や地形、コマンド、データパック、Mojangアカウントによるオンラインモードなどを挙げる。Calcite独自APIのネイティブおよびサンドボックス化WebAssemblyプラグインに対応すると説明している。

## 目的・背景

- READMEによると、CalciteはCalxで一から書かれ、プレイヤーやファーム、データパックから見える挙動について、意図的な差異を除きバニラ互換を目指す。

## 依存関係

- READMEのLinux向け手動導入ではcurlとtarを使用。最小構成のLinuxではlibcurlとCA証明書が必要になる場合がある。初回起動時にMojangからゲームデータをダウンロードする。

## 実行条件

- README記載の配布ビルドはWindows、Linux、macOS向けで、Dockerイメージも案内されている。Linux ARM64とApple Silicon向けのアーカイブも記載。MinecraftのEULAへの同意が必要。Bukkit、Spigot、Paper向けプラグイン、およびFabric、Forge、NeoForge向けmodは動作しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linux/macOSではREADME記載のアーカイブを展開し、calciteディレクトリでeula.txtにeula=trueを設定して./calciteを実行する。Windowsではx64 ZIPを取得・展開し、eula.txtに同意を記載してstart.cmdを実行する。READMEはインストーラーを使う手順とDocker起動例も掲載している。

## 変更履歴

- 2026-12-27: 初回登録
