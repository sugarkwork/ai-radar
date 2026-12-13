---
name: "ZigZag"
genre: "other"
url: "https://github.com/simpsoka/zigzag"
repo: "simpsoka/zigzag"
license: "Apache-2.0"
stars: 1435
language: "Rust"
created: "2026-10-30"
updated: "2026-12-12"
forks: 131
open_issues: 4
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 33522
archived: false
flags: ["unverified"]
risk_notes: "X投稿の11種類のステッチ、素材別プリセット、重なり除去やジャンプステッチ処理の詳細、およびBrother Skitchでの実機テストは、提示されたREADME抜粋では確認できない。READMEにはSkitchへのBluetooth送信対応は記載されている。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/Ryrenz/status/2121408424940282117"]
fetched_at: "2026-12-13T00:24:07.108255+00:00"
---

# ZigZag

## 出来ること

- 公式READMEによると、SVG作品を刺繍ステッチに変換してエディターで調整し、PES、DST、EXP、JEF、VP3形式で書き出せる。Brother Skitch (PP1)へBluetoothで、BrotherまたはBaby Lockの無線LAN対応機へネットワーク経由で送信する機能も説明されている。Rust製のCLIと、AIエージェントがデザインを作成・編集するためのMCP対応を備える。

## 目的・背景

- 刺繍デザインの作成・編集と、刺繍機向けデータの書き出しを行うビジュアルエディター。READMEは、Illustrator、ZigZag、またはエージェントでデザインを作れるとしている。

## 依存関係

- ソースからビルドする場合、`cargo build --release`でCLIとMCPブリッジをビルドできる。GUIエディターとSkitch送信には`--features gui,ble`を指定する。READMEによるとLinuxのGUIビルドにはX11/WaylandおよびOpenGLの開発ライブラリーが必要で、ble用のlibdbusは同梱される。配布版の利用にRustのインストールは不要。

## 実行条件

- README記載の配布条件：macOS 11以降（Apple SiliconおよびIntel）、64-bit Windows 10 version 1709以降またはWindows 11、x86-64 Linux（glibc 2.35以降、X11またはWayland、OpenGL）。MacはDMGを開いてApplicationsへドラッグする。Windowsは最新リリースのセットアップ版を実行するか、ZIPを展開して`ZigZag.exe`を起動する。Linuxはアーカイブを展開して`./zigzag-studio`を実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 公式READMEの配布リンクから利用OS向けパッケージを入手する。
2. README記載の方法でインストールまたは展開し、ZigZagを起動する。
3. SVGを取り込み、ステッチを編集して、使用する刺繍機に合う形式で書き出す。

## 変更履歴

- 2026-12-13: 初回登録
