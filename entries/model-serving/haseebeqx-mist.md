---
name: "mist"
genre: "model-serving"
url: "https://github.com/haseebeqx/mist"
repo: "haseebeqx/mist"
license: "MIT"
stars: 18
language: "Rust"
created: "2026-12-26"
updated: "2027-01-01"
forks: 2
open_issues: 0
commits_30d: 50
commit_cadence: "daily"
commits_90d: 50
size_kb: 4561
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された速度、ビット一致性、対応機能などの性能・動作主張は作者の説明で、独立した実機検証は確認していません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/twryunosuke/status/2138838321761841282"]
fetched_at: "2027-01-02T03:03:35.082626+00:00"
---

# mist

## 出来ること

- READMEによると、Apple Silicon上でMistral 5 NanoおよびMistral 5 Flashの公式チェックポイントをローカル実行し、OpenAI Chat/Completions/Responses APIとAnthropic Messages API互換のHTTPサーバーを提供します。CLI実行、対話REPL、ベンチマーク機能も記載されています。

## 目的・背景

- Mistral 5の公式重みをMac上でローカル実行するためのRust製推論エンジンとして説明されています。

## 依存関係

- READMEは単体のネイティブバイナリで、Pythonなどの実行時依存関係は不要としています。モデル実行には対応するMistral 5チェックポイントが必要です。

## 実行条件

- README記載の対応環境はApple Silicon搭載Macです。Nano-95Bは最低32 GiB、64 GiB推奨、Flash-422Bは64 GiBでNVMeストリーミング可能で、対話速度には128–256 GiB以上を推奨としています。Metal 4関連機能はApple M5/macOS 26以降向けとして記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、install.shでバイナリを導入し、`hf download mistralai/NemoChonk-Nano-95B-A7B-Preview`でNanoチェックポイントを取得してから`mist serve`を起動する流れです。続けて、Claude Codeなどのクライアントの接続例が示されています。

## 変更履歴

- 2027-01-02: 初回登録
