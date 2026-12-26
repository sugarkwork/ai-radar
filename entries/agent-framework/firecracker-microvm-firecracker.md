---
name: "Firecracker"
genre: "agent-framework"
url: "https://github.com/firecracker-microvm/firecracker"
repo: "firecracker-microvm/firecracker"
license: "Apache-2.0"
stars: 38728
language: "Rust"
created: "2017-10-19"
updated: "2026-12-23"
forks: 2834
open_issues: 191
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 46220
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/AKhomssi/status/2136584018397188179"]
fetched_at: "2026-12-26T15:14:36.169030+00:00"
---

# Firecracker

## 出来ること

- Linux KVMを利用して、コンテナや関数ワークロード向けの軽量VM（microVM）を作成・実行する。APIからvCPU数やメモリ、ネットワーク、ディスク、ログ、メトリクスなどを設定できる。

## 目的・背景

- AWSが開発した仮想化技術。公式READMEでは、ハードウェア仮想化による分離とコンテナの速度・柔軟性を組み合わせ、マルチテナントのコンテナ・関数サービスを支えることを目的としていると説明している。

## 依存関係

- ビルドにはDockerが稼働するUnix/Linux環境とbashが必要。通常のmicroVM実行にはLinux KVMを使う。READMEにはNitro SandboxとしてAWS Nitro Systemで実行する選択肢も記載されている。

## 実行条件

- 公式READMEのテスト対象はAWS EC2のmetalインスタンスと記載されたホストOS・カーネル構成。ホストの設定がマルチテナント実行の安全性に関わると説明されている。一般的なホスト環境での対応範囲はREADMEの記載だけでは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README記載のビルド手順：`git clone https://github.com/firecracker-microvm/firecracker`、`cd firecracker`、`tools/devtool build`。ビルド後のバイナリは `build/cargo_target/${toolchain}/debug/firecracker` に置かれる。起動・実行の詳細は公式quickstart guideを参照。

## 変更履歴

- 2026-12-26: 初回登録
