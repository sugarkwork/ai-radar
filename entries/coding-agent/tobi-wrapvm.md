---
name: "wrapvm"
genre: "coding-agent"
url: "https://github.com/tobi/wrapvm"
flags: ["unverified"]
risk_notes: "ライセンスはGitHub APIでunknownと確認されており、利用・再配布条件は不明。 GitHub APIでライセンスを確認できていません。"
repo: "tobi/wrapvm"
stars: 398
forks: 18
open_issues: 3
size_kb: 93
language: "Dockerfile"
created: "2026-11-04"
updated: "2026-11-24"
archived: false
license: "unknown"
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/RoundtableSpace/status/2119773247432544358"]
fetched_at: "2026-11-25T00:14:15.758164+00:00"
---

# wrapvm

> 出典の確認日時: 2026-11-25 00:13 UTC ～ 2026-11-25 00:14 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- エージェント向けのデスクトップVMイメージを提供する。Arch Linux、XFCE、Google Chrome、ブラウザー操作用CLI、デスクトップ操作用CLI、音声環境などを含み、ブラウザー経由でデスクトップを表示できる。CIはイメージをGHCRに公開するとREADMEに記載されている。

## 目的・背景

- エージェントが利用するデスクトップ環境を、単体のContainerfileと起動用ファイルで構成するプロジェクト。Runeや既存マシン向けに、ゲスト内のパスと環境変数を安定した実行時契約として維持するとREADMEに記載されている。

## 依存関係

- READMEではsmolvmでの起動とコンテナ実行の両方を案内している。イメージはarchlinux:latestを基に構築し、aarch64ではカスタムのArch Linux ARM rootfsも指定できるとしている。

## 実行条件

- READMEの記載では、Arch Linuxのx86_64とARM64を対象とする。デスクトップ表示には6080番ポート、ChromeのCDPには9222番（ゲストインターフェースでは9223番）を使う。smolvm起動時のホスト側ポートはWRAPVM_DESKTOP_PORTで変更できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、作業ディレクトリで `./wrapvm` を実行するとsmolvmマシンを起動し、コンテナ利用時は `docker run -d -p 127.0.0.1:6080:6080 ghcr.io/tobi/wrapvm:desktop` を実行する。コンテナの表示用サインインリンクは `docker exec <id> wrap-desktop url` で取得する。

## 変更履歴

- 2026-12-05: 初回登録
