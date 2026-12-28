---
name: "KouRoute"
genre: "other"
url: "https://github.com/kouhei1970/KouRoute"
repo: "kouhei1970/KouRoute"
license: "MIT"
stars: 31
language: "Python"
created: "2026-12-26"
updated: "2026-12-27"
forks: 2
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 1519
archived: false
flags: ["unverified"]
risk_notes: "投稿にある複雑基板での他ツールとの比較結果は、提供されたREADME本文の範囲では確認できていない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137188424402739421"]
fetched_at: "2026-12-28T02:37:17.198216+00:00"
---

# KouRoute

## 出来ること

- KiCadの`.kicad_pcb`を入力して自動配線し、KiCadのDRCを実行して違反した配線を引き直す。GNDなどの面への接続、既存配線を残して不足分を引く`--keep-tracks`にも対応。部品配置機能では小さな部品や設定したIC・FETなどを配置できる。元の基板ファイルは変更せず、別ファイルに結果を出力する。

## 目的・背景

- KiCadで設計する基板の配線を自動化するツール。READMEには、配線のほか部品配置も任せられるとある。配置結果や配線結果はKiCadで確認し、必要に応じて手作業で修正する前提。

## 依存関係

- README記載の必要条件はPython 3.8以降、numpy、Cコンパイラ（gcc、clangなど）、make。KiCad 10以降では`kicad-cli`を使用し、KiCad 7〜9ではPythonの`pcbnew`があれば動作するよう作られている。

## 実行条件

- README記載では、配線はKiCad 7〜10の複数環境とKiCad 11開発版で確認され、WindowsおよびLinuxのKiCad 11は未確認。配置はLinuxのKiCad 7〜10で確認され、macOSとKiCad 11では未確認。投稿・READMEの作者による確認報告であり、独立実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- KiCadで回路図を基板に取り込み、部品を配置し、`Edge.Cuts`に外形を描いて設計ルールを設定・保存する。`.kicad_pcb`と`.kicad_pro`を同じフォルダに置き、READMEの手順に従ってPython環境とnumpyを用意したうえで、`python3 kouroute route 基板の名前.kicad_pcb -c 設定ファイルの名前.json`を実行する。生成された`_routed.kicad_pcb`をKiCadで開き、層ごとに配線、未接続、DRC、電源線幅、高速線などを確認する。

## 変更履歴

- 2026-12-28: 初回登録
