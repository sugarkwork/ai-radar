---
name: "Windows Sandboxes: a window into the software that powers the world"
genre: "article"
url: "https://modal.com/blog/windows-sandboxes-available-beta"
published: "2026-12-14"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/OLDPANN/status/2135674225692467227"]
fetched_at: "2026-12-23T13:03:05.350641+00:00"
---

# Windows Sandboxes: a window into the software that powers the world

## テーマ

- ModalのWindows Server 2025 Sandbox公開ベータの技術記事。Windows環境でのエージェント実行、GUI操作、並列テスト向けに起動例と環境の再利用手順を紹介する。

## 著者の主張

- Modalは各Sandboxが独立したCloud Hypervisor/KVMのmicroVMで動作し、1920×1080のデスクトップを備えると説明する。Python例ではApp.lookupでアプリを取得し、Image.from_name("modal/base/windows-server:latest")を指定してSandbox.createで起動する。execでコマンドを実行し、finallyでterminateを呼ぶ。環境を再利用する場合は標準イメージで起動し、必要なアプリをインストールしてファイルシステムをスナップショットに保存する。記事掲載料金はCPU $0.2129/CPU時、メモリ $0.0240/GiB時。CPUは要求量と実使用量の大きい方を秒単位で課金し、メモリはピーク使用量を見込んで指定するという。

## 裏取り・注意点

- 公式ガイドでも起動方法、料金、512 GiBのディスク、GUI操作用ライブラリを確認。Windowsはベータで、メモリのバースト、GPU、ARM64は非対応と記載される。全Linux機能との互換性はなく、制限一覧の確認が必要。実用性・再現性は未確認（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Modal公式ブログ（2026-12-14）https://modal.com/blog/windows-sandboxes-available-beta
Modal公式ガイド https://modal.com/docs/guide/sandbox-windows

## 変更履歴

- 2026-12-23: 初回登録
