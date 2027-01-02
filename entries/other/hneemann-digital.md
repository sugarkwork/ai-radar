---
name: "Digital"
genre: "other"
url: "https://github.com/hneemann/Digital"
repo: "hneemann/Digital"
license: "GPL-3.0"
stars: 6266
language: "Java"
created: "2016-06-28"
updated: "2026-11-20"
forks: 630
open_issues: 211
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 41105
archived: false
flags: ["unverified"]
risk_notes: "作者は性能やテストカバレッジを説明しているが、ここでは独立した実測として確認していない。READMEでは日本語翻訳は対応言語として記載されていない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/AKhomssi/status/2139325582882034129"]
fetched_at: "2027-01-02T12:36:35.027729+00:00"
---

# Digital

## 出来ること

- 教育向けのデジタル論理回路設計・シミュレーション。組合せ回路・順序回路の解析と合成、テストケース実行、信号状態の測定グラフ、FSM編集、74xx ICライブラリ、VHDL/Verilog連携、回路のVHDL/Verilog出力、SVG出力に対応するとREADMEに記載。

## 目的・背景

- READMEでは教育目的のツールと説明されている。作者はLogisimのアーキテクチャ上の課題を理由に、Digitalを一から実装した経緯を記載している。

## 依存関係

- 実行にはJRE 8以上が必要。VHDL記述の部品をシミュレーションする場合はghdl、Verilog記述の部品ではIcarus Verilogが必要とREADMEに記載。

## 実行条件

- 配布ZIPを展開して使用し、インストールは不要。Linuxではシェルスクリプト、WindowsとmacOSではJARファイルを起動する。起動に問題がある場合のコマンド例は `java -jar Digital.jar`。

対応言語: README記載のドキュメントおよびアプリ翻訳は英語、ドイツ語、スペイン語、ポルトガル語、フランス語、イタリア語、簡体字中国語。（出典: https://github.com/hneemann/Digital）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README記載のDigital.zipを取得して展開し、OSに応じてLinuxのシェルスクリプトまたはWindows/macOSのJARファイルを起動する。JRE 8以上を用意する。

## 変更履歴

- 2027-01-02: 初回登録
