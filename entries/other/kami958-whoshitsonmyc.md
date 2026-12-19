---
name: "WhoShitsOnMyC"
genre: "other"
url: "https://github.com/Kami958/WhoShitsonMyC"
repo: "Kami958/WhoShitsonMyC"
license: "GPL-3.0"
stars: 1643
language: "Python"
created: "2026-07-11"
updated: "2026-12-12"
forks: 59
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 7
size_kb: 14534
archived: false
flags: []
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
risk_notes: ""
sources: ["https://x.com/ruyi3699/status/2122094542711292081"]
fetched_at: "2026-12-19T23:08:08.432408+00:00"
---

# WhoShitsOnMyC

## 出来ること

- Windowsのディスクスナップショットを2回分比較し、増減したフォルダーを特定する。比較ツリーは増減量で並べ替えでき、実際のディスク占有量と論理サイズを切り替えられる。待機削除リストで確認してから一括削除する機能、ディレクトリ移行、指定ディレクトリの書き込み監視、定期または空き容量しきい値による自動スキャンもREADMEに記載されている。これらはREADMEの説明であり、独立した動作確認ではない。

## 目的・背景

- ディスク容量が後から減った際、前回のスナップショットと比較して増加した場所を調べるためのWindowsディスク空間管理ツール。

## 依存関係

- READMEは、任意のコマンドラインツールとSkillの利用にNode.js 18以上を挙げている。デスクトップ画面にはMicrosoft Edge WebView2が必要。

## 実行条件

- README記載の対応OSはWindows 10/11。デスクトップ版は配布された単一の.exeを実行する方式。管理者権限での実行を推奨し、MFTスキャンの高速化と保護されたディレクトリの読み取りが可能になるとREADMEは説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 同じ権限で実行し、［＋ 新建扫描］からC:\または対象ディレクトリの基準スナップショットを作る。
2. 容量が減った後、同じディレクトリを再スキャンして現在のスナップショットを作る。
3. 基準と現在のスナップショットを選び、［对比］を押して増減したディレクトリを確認する。
4. 削除・移行・監視を行う場合は、対象を確認してから判断する。

## 変更履歴

- 2026-12-19: 初回登録
