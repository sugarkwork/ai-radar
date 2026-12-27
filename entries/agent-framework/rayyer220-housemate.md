---
name: "Housemate"
genre: "agent-framework"
url: "https://github.com/RaYYeR220/housemate"
repo: "RaYYeR220/housemate"
license: "MIT"
stars: 63
language: "Python"
created: "2026-11-10"
updated: "2026-11-10"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 68
size_kb: 2920
archived: false
flags: ["unverified"]
risk_notes: "README添付が途中で切れており、後半の仕様は確認できていない。Hermes 0.23.0以上、STT有効化、TTS音声、プラグイン有効化などの条件が必要。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2125076982295650787"]
fetched_at: "2026-12-27T21:30:05.681281+00:00"
---

# Housemate

## 出来ること

- Hermesを使う部屋ごとの音声端末を、現行ブラウザーのあるスマートフォン、タブレット、PCで構成する。READMEには、ウェイクワード検出後に質問した部屋へ音声で返答する仕組み、複数端末の応答選択、部屋間のインターコムとアナウンス、タイマーとアラーム、画面カード、危険なコマンドの音声承認、Hermes DesktopのRooms画面が説明されている。

## 目的・背景

- 手元の古い端末を部屋のスピーカーとして利用し、自分のツールやメモリ、承認機能を使うHermesエージェントを音声で操作することを目的としている。READMEでは、専用ハードウェアの購入やアプリのインストールは不要と説明されている。

## 依存関係

- READMEのQuick startには、Housemateを有効化すると aiohttp、numpy、onnxruntime、cryptography、qrcode をインストールすると記載されている。ウェイクワード検出はopenWakeWord、音声区間検出はSilero VADを使うと説明されている。

## 実行条件

- README記載の条件はHermes 0.23.0以上、speech-to-text有効（stt.enabled: true、任意のプロバイダー）、TTS音声。端末側には現行ブラウザーが必要。端末の初回接続には同一Wi-Fi上でQRコードを読み取り、自己署名証明書の指紋を確認して続行する手順が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに従い、`hermes plugins install housemate`、`hermes plugins enable housemate`、`hermes config set platforms.housemate.enabled true`を実行する。Webappが未有効なら`hermes config set webapp.enabled true`を設定し、`hermes gateway restart`後に`hermes webapp`を起動する。WebappのCapabilities → PluginsでHousemateのDesktopを有効にし、Rooms画面から端末のQRコードを読み取り、表示された6桁コードを承認してペアリングする。

## 変更履歴

- 2026-12-27: 初回登録
