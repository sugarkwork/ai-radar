---
name: "wa-voice-transcript"
genre: "other"
url: "https://github.com/Panzer-Sigma/wa-voice-transcript"
repo: "Panzer-Sigma/wa-voice-transcript"
license: "Apache-2.0"
stars: 8
language: "Python"
created: "2026-12-15"
updated: "2026-12-15"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 2398
archived: false
flags: ["unverified"]
risk_notes: "文字起こし精度や各環境での実用性は独立検証していない。READMEのインストール手順はGit BashまたはLinux/macOSのシェルで実行し、依存物やモデルを取得する。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2133049553909629281"]
fetched_at: "2026-12-26T07:03:11.921042+00:00"
---

# wa-voice-transcript

## 出来ること

- READMEによると、WhatsAppの個人DMで送受信する音声メモをローカルで文字起こしし、同じチャットで音声メモへの引用返信として投稿するHermes Agentプラグイン。グループは対象外。文字起こしはParakeetを主エンジン、faster-whisperをフォールバックとして使うと説明されている。READMEでは音声をホスト外へ送らず、DMでエージェントを起動しない設計とされる。これらの機能・プライバシー特性は作者の説明であり、独立検証はしていない。

## 目的・背景

- READMEは、Hermes標準の文字起こしがエージェントのターン開始時に行われ、許可リスト上の送信者が対象になるのに対し、このプラグインはDM両方向の音声メモを文字起こしし、エージェントの応答処理から分離すると説明している。受信にWhatsRust、返信送信にBaileysブリッジを使う構成も記載されている。

## 依存関係

- README記載の要件はHermes Agent 0.23以降（ソースから導入）、Git、curl、WhatsAppを使える電話と追加リンク端末2台。Node.jsとffmpegはHermes同梱のツールを利用する。WhatsRustのソースビルド時はRustが必要。Parakeetモデルに約740 MB、ディスク容量は約1 GB（ソースビルド時は約3 GB）と記載。

## 実行条件

- READMEによるとWindows 10/11ではGit Bashを使用し、LinuxとmacOSでも利用可能。ただし自動起動タスクはWindows向けで、Linux/macOSではsystemdまたはlaunchdに置き換える。WindowsおよびLinux x86_64ではWhatsRustのビルド済みバイナリを取得し、それ以外の環境または--build指定時は固定されたソースからビルドする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、Git BashまたはLinux/macOSのシェルで `curl -fsSL https://raw.githubusercontent.com/Panzer-Sigma/wa-voice-transcript/main/get.sh | bash -s -- --owner <WhatsApp番号>` を実行し、`--owner`には数字のみの番号を指定する。その後、電話のWhatsAppでLinked devicesからWhatsRustとHermes Agentの2端末をリンクする。READMEではインストーラーがプラグイン、Parakeetモデル、Hermes設定、WhatsRust、ブリッジ修正をセットアップするとしている。実行や導入の検証はしていない。

## 変更履歴

- 2026-12-26: 初回登録
