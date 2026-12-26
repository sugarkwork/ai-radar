---
name: "Open-IOV"
genre: "other"
url: "https://github.com/arthurrasmusson/open-iov"
flags: ["unverified"]
risk_notes: "READMEには実験的なホストアクセラレーションの例と記載がある。投稿にあるRTX 3090で4台・各4GB、CUDA性能、RTX 50シリーズ対応などは、提示されたREADME部分では確認できず、独立した動作確認もしていない。README記載の機能・対応範囲も独立検証済みとは扱わない。 GitHub APIでライセンスを確認できていません。"
repo: "arthurrasmusson/open-iov"
stars: 216
forks: 30
open_issues: 7
size_kb: 52340
language: "HTML"
created: "2026-12-05"
updated: "2026-12-24"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/NFT_Chen/status/2136935589325025505"]
fetched_at: "2026-12-26T23:37:50.694543+00:00"
---

# Open-IOV

## 出来ること

- READMEの説明では、Linuxホスト上のNVIDIA GPUをLinuxまたはWindowsのKVMゲストで共有し、ゲスト側の標準NVIDIAドライバーからCUDA、Direct3D、OpenGL、Vulkanを利用する構成を目指す。仮想GPUを作成し、libvirtまたはQEMUでゲストへ割り当てる手順がある。機能説明と動作例はいずれもプロジェクト自身の記載で、独立確認はしていない。

## 目的・背景

- READMEは、GPUのGMMUページテーブルとハードウェアのチャネルスケジューリングを使い、APIをホスト側で変換する方式や専用ゲストドライバーを使う方式とは異なるGPU共有を説明している。また、NVIDIA vGPUのライセンスサーバーや専用カードを必要としないと主張している。これらはREADMEに記載された設計説明であり、独立検証済みの効果ではない。

## 依存関係

- READMEのクイックスタート例はUbuntu 24.04、x86_64、Q35ゲスト、Turing TU104 GPUを使用する。ホスト側の例ではgit、build-essential、実行中カーネル用ヘッダー、uuid-runtime、QEMU/KVM、libvirt関連パッケージを導入し、カーネルモジュールをビルドする。

## 実行条件

- READMEの例ではCPU仮想化とIOMMUをファームウェアで有効にし、共有対象GPUをホストのディスプレイサーバーから解放してからvgsp.koに渡す。初回例はLinux VM 1台に2 GiBの仮想GPUを割り当てる手順。Secure Boot環境では登録済み鍵で署名したモジュールが必要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の1.0.9手順は、(1) ホストとSSH接続できる停止済みVMを準備、(2) リポジトリを1.0.9タグで取得してmake kernelとmake test-fastを実行、(3) GPUをvgsp.koに渡して物理起動チェックを行う、(4) mdev_supported_typesから利用可能なプロファイルを選びUUIDを使って仮想GPUを作成、(5) UUIDをlibvirtのhostdev設定に加えてVMを起動、(6) ゲスト内に標準NVIDIAドライバーを入れ、nvidia-smiや用途別コマンドで確認、という流れ。READMEはボード固有のファームウェア設定やRAM登録手順も参照するよう案内している。

## 変更履歴

- 2026-12-26: 初回登録
