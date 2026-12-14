---
name: "Rizin"
genre: "other"
url: "https://github.com/rizinorg/rizin"
repo: "rizinorg/rizin"
license: "LGPL-3.0"
stars: 4309
language: "C"
created: "2020-09-30"
updated: "2026-12-14"
forks: 780
open_issues: 790
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 173343
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/0xluffy_eth/status/2131728291124179002"]
fetched_at: "2026-12-14T10:47:54.594187+00:00"
---

# Rizin

## 出来ること

- 公式READMEによると、Rizinはバイナリ解析、コードの逆アセンブル、プログラムのデバッグ、フォレンジック、ディスクファイルを開けるスクリプト可能なコマンドライン16進エディタなどに使えるリバースエンジニアリングフレームワーク。`rz-bin`、`rz-asm`、`rz-diff`、`rz-hash`、`rz-find`など用途別ツールも含む。

## 目的・背景

- 公式READMEは、Rizinをradare2から派生し、使いやすさ、機能、整理された設計を重視するプロジェクトと説明している。

## 依存関係

- README記載のソースビルドではMesonが必要で、例としてバージョン0.55.0以上を挙げている。その他の依存関係はREADMEの提示情報からは不明。

## 実行条件

- READMEはWindows 7以降、Apple macOS/iOS/iPadOS、GNU/Linux、複数のBSD系OS、Android、QNX、Solaris/Illumos、Haiku、GNU/Darwin、GNU/Hurdを対応OSとして列挙している。ソースからビルドするにはMesonを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのソースビルド手順: `git clone https://github.com/rizinorg/rizin`、`meson setup build`、`meson compile -C build`、`sudo meson install -C build`。インストール後は`rizin`で起動できる。事前にMeson 0.55.0以上を用意するよう案内されている。

## 変更履歴

- 2026-12-14: 初回登録
