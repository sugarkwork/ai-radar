---
name: "Universal G-Code Sender"
genre: "other"
url: "https://github.com/winder/Universal-G-Code-Sender"
repo: "winder/Universal-G-Code-Sender"
license: "GPL-3.0"
stars: 2307
language: "Java"
created: "2012-06-26"
updated: "2026-12-16"
forks: 830
open_issues: 200
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 42
size_kb: 164751
archived: false
flags: ["unverified"]
risk_notes: "投稿文のAIエージェント連携、応力シミュレーション、5軸CNCツールパス生成について、対象リポジトリのREADMEでは確認できない。READMEが説明するのはGコード送信、対応コントローラー、基本的なエディターやツールパス用デザイナー等。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/everyonebpup/status/2135761279956447303"]
fetched_at: "2026-12-24T03:37:51.098875+00:00"
---

# Universal G-Code Sender

## 出来ること

- Java製のクロスプラットフォームなGコード送信ソフト。READMEにはGRBL、TinyG、g2core、Smoothiewareとの互換性、基本的なGコードエディター、プラグイン、Gコードツールパス生成用のベクターデザイナーが記載されている。

## 目的・背景

- CNCコントローラーへGコードを送信するためのオープンソースソフトウェア。投稿文のAIを使った機械設計スタジオという説明は、このリポジトリのREADMEでは裏付けられていない。

## 依存関係

- READMEの技術詳細には、シリアル通信向けJSSCまたはJSerialComm、OpenGL向けJogAmp、NetBeans Platform、幾何変換向けJTS、SVG読み込み向けBatikが挙げられている。

## 実行条件

- READMEにはWindows 64-bit、macOS x64・ARM64、Linux x64・ARM64向けの配布物が掲載されている。開発・コンパイルにはMavenとJava 25を使用すると記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDownloadsから対象OSの配布物を取得して展開し、`bin/ugsplatform`を起動する。

## 変更履歴

- 2026-12-24: 初回登録
