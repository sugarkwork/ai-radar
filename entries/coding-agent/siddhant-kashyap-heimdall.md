---
name: "Glide"
genre: "coding-agent"
url: "https://github.com/Siddhant-Kashyap/Heimdall"
repo: "Siddhant-Kashyap/Heimdall"
license: "MIT"
stars: 1
language: "Rust"
created: "2026-12-18"
updated: "2026-12-22"
forks: 0
open_issues: 0
commits_30d: 45
commit_cadence: "daily"
commits_90d: 45
size_kb: 1557
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、Androidの画面操作はアプリが付けたボタン名を手掛かりに危険操作を判定するため、誤った名前のボタンは検出をすり抜ける可能性がある。また、一部のアプリはアクセシビリティ操作を拒否したり画面情報を隠したりする。いずれもREADMEの説明であり、独立した動作検証は未実施。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2135748944919474465"]
fetched_at: "2026-12-24T04:17:17.910372+00:00"
---

# Glide

## 出来ること

- 既存のClaude Code、Codex、ローカルモデル、OpenAI互換またはAnthropic互換APIを、音声入力とデスクトップ操作で利用するRust製の音声レイヤー。音声認識にはローカルのParakeet TDT 0.6Bを使い、音声出力にはEdge TTSを使う。GNOMEのアクセシビリティ情報を読み、操作対象を番号で指定する。情報が得られない場合はスクリーンショットによる操作に切り替える。危険な操作やSend、Delete、Payなどのボタン操作は確認を求め、操作を記録する。Android端末とのペアリングにも対応する。

## 目的・背景

- READMEでは、利用者がすでに使っているAIエージェントを、Linuxコンピューターへの音声・画面操作に接続するツールとして説明されている。独自のAIモデルは同梱しない。

## 依存関係

- README記載の構成要素はRust、音声認識モデルParakeet TDT 0.6B、音声出力のEdge TTS、PipeWireのWebRTCエコーキャンセラー、GNOME Shell拡張とAT-SPI。没入モードにはWebカメラとChromeまたはChromiumが必要。Androidとの接続にはirohを使用する。

## 実行条件

- デスクトップ版はx86-64のLinux、GNOME 45以降のWayland環境、PipeWire、マイク、インターネット接続、ビルドと音声モデル用の空き容量が必要。READMEでは実行時メモリ約1 GB、初回セットアップで約480 MBの音声モデルをダウンロードすると説明されている。AndroidアプリはAndroid 12以降。別アプリ内での操作には、README記載のフル版をUSB経由でビルド・インストールし、アクセシビリティ権限を有効化する必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの導入手順では、Linuxに必要なシステムパッケージ、Rust、uv、利用するエージェントをセットアップし、公式リポジトリをcloneして `cargo build --release` を実行する。続いて `./target/release/glide setup` で音声モデルを取得し、`./target/release/glide install` でインストールする。再ログイン後、Super+Gで音声操作を開始する。

## 変更履歴

- 2026-12-24: 初回登録
