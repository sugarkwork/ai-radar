---
name: "Pico.Lab"
genre: "other"
url: "https://github.com/CoretechR/PicoLab"
repo: "CoretechR/PicoLab"
license: "GPL-3.0"
stars: 393
language: "C"
created: "2026-10-18"
updated: "2026-11-02"
forks: 44
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 88497
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は調整可能な電源とライブ監視を一般機能として記載しているが、公式READMEでは電源コントローラーはPico.Lab基板使用時のみ利用可能と明記。 投稿では調整可能な電源機能が一般機能のように記載されていますが、公式READMEではPico.Lab基板使用時のみ利用可能とされています。測定性能などの実機での独立確認はしていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2125514838994800728"]
fetched_at: "2026-12-28T17:32:28.631441+00:00"
---

# Pico.Lab

## 出来ること

- READMEによると、4チャンネルのオシロスコープ、8チャンネルのロジックアナライザー、GPIO制御、データロガー、UART端末、I2C・SPIマスターを備える。調整可能な電源とリアルタイム監視はPico.Lab基板使用時に利用できる。

## 目的・背景

- 作者は、センサーや周辺機器の簡単な組み込みデバッグに使うツールキットとして説明している。READMEでは、専用計測器より性能が大幅に低いと述べている。

## 依存関係

- ソースからビルドする場合、Raspberry Pi Pico SDK、CMake、NinjaまたはMake、GCC ARM Embedded Toolchainが必要とREADMEに記載されている。

## 実行条件

- README記載の対応ボードはカスタムPico.Lab基板、Raspberry Pi Pico（RP2040）、Pico 2（RP2350）。ファームウェアを.uf2形式で書き込み、USB接続後にブラウザーで開く。ホストソフトウェアやドライバーは不要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対応するRP2040またはRP2350用.uf2を取得し、BOOTSELモードでボードを接続してドライブへ.uf2をコピーする。USB接続後、ブラウザーでhttp://pico.labを開く。

## 変更履歴

- 2026-12-28: 初回登録
