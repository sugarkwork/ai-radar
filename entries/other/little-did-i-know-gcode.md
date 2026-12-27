---
name: "G-Code Modifier"
genre: "other"
url: "https://github.com/little-did-I-know/Gcode"
repo: "little-did-I-know/Gcode"
license: "MIT"
stars: 74
language: "G-code"
created: "2026-02-20"
updated: "2026-12-27"
forks: 4
open_issues: 0
commits_30d: 42
commit_cadence: "daily"
commits_90d: 60
size_kb: 65547
archived: false
flags: ["unverified"]
risk_notes: "READMEは解析結果を推定値と説明し、複数の入力が仮定に基づくとしている。Curaのオブジェクトを1つずつ印刷するG-codeは解析できず、複数材料ファイルのAdvanced設定には選択中材料の既定値のみが表示される。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2137084779489337529"]
fetched_at: "2026-12-27T12:38:54.209573+00:00"
---

# G-Code Modifier

## 出来ること

- G-codeを3Dで表示してレイヤーや移動を確認し、印刷シミュレーション、解析、個別移動の編集・削除、変更内容の比較と書き出しができる。穴の検出と停止位置の自動追加、停止・フィラメント変更・Zオフセット等の変更にも対応するとREADMEに記載されている。

## 目的・背景

- インストールなしでブラウザーからG-codeを確認・編集し、印刷前に潜在的な問題を検査するためのツール。解析結果は推定値で、複数の入力に仮定が含まれるとREADMEに明記されている。

## 依存関係

- 利用時の依存関係はREADMEに記載なし。開発用ビルドは依存関係なしのNode.jsスクリプトと説明されている。

## 実行条件

- ライブ版をブラウザーで開くか、gcode-modifier.htmlをローカルで開く。READMEではWebGL2が必要とされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ライブ版を開き、ファームウェア（Bambu Lab、Klipper、Marlin、RepRapFirmware）を選択し、.gcode／.gco／.gファイルをページにドロップする。レイヤー表示、解析、変更、書き出しを行う。PrusaSlicer利用時は、READMEによると既定のバイナリG-code出力を無効にしてプレーンな.gcodeを出力する。

## 変更履歴

- 2026-12-27: 初回登録
