---
name: "GRBL-Plotter"
genre: "other"
url: "https://github.com/svenhb/GRBL-Plotter"
repo: "svenhb/GRBL-Plotter"
license: "GPL-3.0"
stars: 916
language: "C#"
created: "2016-06-16"
updated: "2026-12-30"
forks: 208
open_issues: 25
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 31
size_kb: 400047
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/hsianghui/status/2139137461255348502"]
fetched_at: "2027-01-02T05:04:02.433895+00:00"
---

# GRBL-Plotter

## 出来ること

- Windows向けのGRBL用GCode sender。SVG、DXF、HPGL、ドリルファイル、Gerber、CSV、画像、GCodeを読み込み、テキスト、簡単な図形、バーコード、QRコードからGCodeを作成できる。ドラッグナイフ向けパス変更、ドラッグツール補正、閉じたパスへのハッチ塗りつぶし、パスのタイル化、GCode変換・編集、GRBL機械制御などをREADMEに記載。SVGはInkscape生成データ、DXFはLibreCAD生成データでテストしたとの記載がある。

## 目的・背景

- GRBLマシン向けにGCodeを取り込み、変換・作成して送信し、機械を制御するためのアプリケーション。レーザー、ペンプロッター、CNCなどでの利用例が挙げられている。

## 依存関係

- READMEのビルド要件はVisual Studio 2026と.NET Framework 4.8。実行時の追加依存関係はREADMEに記載なし。

## 実行条件

- READMEではWindows向けとされ、.NET Framework 4.8を使用。GRBL 1.1および0.9をサポートすると記載。LinuxについてはREADMEから別の説明への案内がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リリースページから配布ZIPを取得して展開し、README記載のアプリケーションファイルを起動する。GCodeを送る場合はGRBL機械への接続が必要。READMEに記載された具体的な導入手順はこの範囲。

## 変更履歴

- 2027-01-02: 初回登録
