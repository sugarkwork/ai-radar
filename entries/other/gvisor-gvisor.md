---
name: "gVisor"
genre: "other"
url: "https://github.com/gvisor/gvisor"
repo: "gvisor/gvisor"
license: "Apache-2.0"
stars: 20427
language: "Go"
created: "2018-04-26"
updated: "2026-12-26"
forks: 2169
open_issues: 1417
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1429365
archived: false
flags: ["unverified"]
risk_notes: "READMEはVMに近いセキュリティ上の利点を説明する一方、コンテナに渡すデータには注意が必要とも記載している。個別環境での安全性や性能は未検証。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/AKhomssi/status/2136584018397188179"]
fetched_at: "2026-12-26T15:14:49.163786+00:00"
---

# gVisor

## 出来ること

- Linuxライクなインターフェースをユーザー空間で実装するアプリケーションカーネル。OCIランタイムrunscを備え、DockerやKubernetesと連携してサンドボックス化したコンテナを実行できる。

## 目的・背景

- 通常のコンテナは共有カーネルを使うため、未信頼コードを追加の隔離なしで動かす用途にはリスクがあるとして、アプリケーションから見えるホストカーネルの範囲を制限する目的で開発されている。READMEはVMに近いセキュリティ上の利点を説明しているが、利用可能なデータの管理など、別途注意すべき点も示している。

## 依存関係

- README記載のビルド要件はLinux 5.9以降とDocker 17.09.0以降。ビルド依存関係は通常ビルドではビルドコンテナに含まれる。Bazelを直接使う場合は、リポジトリの.bazelversionに合うバージョンを使うよう案内されている。

## 実行条件

- ソースビルドはx86_64とARM64に対応。READMEの標準ビルド手順はmake release-tarball DESTINATION=bin/でtarballを作成し、/usr/local/binへ展開する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linux 5.9以降とDocker 17.09.0以降を用意し、リポジトリの手順に従ってmake release-tarball DESTINATION=bin/を実行。その後、sudo tar -C /usr/local/bin -xf bin/gvisor.tar.bz2で展開する。READMEにはDocker・Kubernetesとの連携やテスト手順も記載されている。

## 変更履歴

- 2026-12-26: 初回登録
