---
name: "Tuxemon"
genre: "other"
url: "https://github.com/Tuxemon/Tuxemon"
repo: "Tuxemon/Tuxemon"
license: "GPL-3.0"
stars: 1209
language: "Python"
created: "2014-12-19"
updated: "2026-12-06"
forks: 255
open_issues: 176
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 38
size_kb: 344457
archived: false
flags: ["unverified"]
risk_notes: "READMEはAndroidを「some support」としており、対応範囲は明記されていない。ビルドスクリプトは専用VMまたはコンテナでの使用を推奨している。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2124072830740386025"]
fetched_at: "2026-12-26T10:37:37.776651+00:00"
---

# Tuxemon

## 出来ること

- READMEによると、ゲームデータは編集・拡張できるJSON形式で、マップはTiled Map Editorで作成できる。ゲームスクリプト、会話、マップ上の操作、NPCスクリプトでストーリーを構成できる。キーボード、マウス、ゲームパッド入力に対応し、393体のモンスター、274種類のバトル技などを収録すると説明されている。

## 目的・背景

- READMEでは、Tuxemonをオープンソースのモンスター対戦RPGと説明している。ゲーム内容をJSONで変更・拡張でき、Pythonコードもコンパイラなしで変更できるとしている。

## 依存関係

- READMEにはPython 3.10のバッジがある。その他の依存関係は、提供されたREADME本文からは確認できない。

## 実行条件

- READMEはWindows、Linux、OS Xでの実行と、Androidの一部サポートを挙げている。Androidの対応範囲は明記されていない。ビルドスクリプトについては、パッケージを追加・削除しOSに影響する可能性があるため、専用VMまたはコンテナでの実行を推奨している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- マップ作成にはTiled Map Editorを使用する。ゲームデータはJSONで編集でき、ストーリーはゲームスクリプト、会話、マップ操作、NPCスクリプトで記述できる。インストール手順の詳細はREADMEが案内するdocs/installation.mdにあるが、同ファイルの内容は今回確認していない。

## 変更履歴

- 2026-12-26: 初回登録
