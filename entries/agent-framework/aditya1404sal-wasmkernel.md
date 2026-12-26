---
name: "wasmkernel"
genre: "agent-framework"
url: "https://github.com/Aditya1404Sal/wasmkernel"
repo: "Aditya1404Sal/wasmkernel"
license: "MIT"
stars: 87
language: "Rust"
created: "2026-12-08"
updated: "2026-12-25"
forks: 4
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 5913
archived: false
flags: ["unverified"]
risk_notes: "性能値はREADME記載のApple M5 Proでの作者測定。独立検証は未実施です。サーバーは外部の不信なアカウント向けに未強化とREADMEおよびSECURITY.mdで説明されています。公開サービスとしての利用は避け、ローカルまたは単一テナント用途に限定してください。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/KOF97AI/status/2136837516531540421"]
fetched_at: "2026-12-26T15:26:01.164676+00:00"
---

# wasmkernel

## 出来ること

- wasmtime上でWebAssemblyにコンパイルしたLinuxカーネルをRustプロセス内で実行し、Alpineとapkを備えたサンドボックスを開く。コード実行には時間制限、CPU数、メモリ量、接続可能なホストの指定ができ、egressの既定値は接続なし・DNSなし。実行中のサンドボックスのfork、状態のsaveと再起動後のrestoreにも対応するとREADMEは説明しています。

## 目的・背景

- AIエージェントが生成したコードを、VM・コンテナ・root権限なしで実行する用途をREADMEで提示しています。HTTPサーバー用crateもありますが、READMEは他者のアカウント向けに未強化と明記しています。

## 依存関係

- README記載の要件はRust 1.95以降、wasmtime 48です。初回ビルドではwasmtimeとCraneliftもコンパイルされます。

## 実行条件

- macOSまたはLinuxのarm64・x86_64。Apple M5 Pro Mac、arm64 Linux VMでテストし、arm64・x86_64 LinuxはCIで確認したとREADMEにあります。x86_64 macOSは未テスト。サンドボックスごとのCPU数は1〜16で、既定メモリは512 MiBです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startでは、まずリリースから`smp.wasm`、`alpine.erofs`、`SHA256SUMS`を`kernels/`へ取得し、Cargo依存に`wasmkernel-sandbox = "0.1"`を追加します。Rustコードで`Sandboxes::new(Config { kernels: Kernels::Set(...), cpus: 4, prepare: ..., egress: ..., save_dir: ..., ..Default::default() })`を作成し、`open`、`run`、`fork`、`save`を呼び出して`cargo run --release`で実行します。サンプルではPythonをapkで導入し、`python3 -c 'print(6 * 7)'`を実行します。apkの取得にはegressでAlpineミラーへの接続許可が必要です。

## 変更履歴

- 2026-12-26: 初回登録
