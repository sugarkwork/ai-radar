---
name: "Ram-Altman"
genre: "other"
url: "https://github.com/IainKay/ram-altman"
repo: "IainKay/ram-altman"
stars: 2387
forks: 72
open_issues: 35
size_kb: 16
language: "Shell"
created: "2026-11-05"
updated: "2026-11-06"
archived: false
license: "Unlicense"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/RoundtableSpace/status/2119743048179441916"]
fetched_at: "2026-11-24T10:18:32.911004+00:00"
---

# Ram-Altman

> 出典の確認日時: 2026-11-24 10:17 UTC ～ 2026-11-24 10:18 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Linuxの総RAM・使用中RAM・利用可能RAMを記録し、利用可能RAMが設定した割合を超えると、1日最大1通のメールを送る。CSVへの記録、状態表示、メール送信前のプレビューに対応するとREADMEは説明している。

## 目的・背景

- Sam AltmanのRAMに関する発言を題材に、PCで余っているRAMをメールで報告するジョーク用スクリプト。READMEは、DRAM不足の解決にはならないと明記している。

## 依存関係

- READMEによると、Linux、Bash、およびsendmail、msmtp、mailのいずれかのメール送信コマンドが必要。

## 実行条件

- READMEによると、スクリプトは`/proc/meminfo`を読むためmacOSでは動作しない。宛先と送信元アドレスの設定が必要。メール送信を試さずにプレビューする`--dry-run`がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、リポジトリを取得し、スクリプトに実行権限を付けて`./ram-altman.sh --status`または`./ram-altman.sh --dry-run`を実行すること。定期実行にはcrontabを使い、`RAM_ALTMAN_TO`と`RAM_ALTMAN_FROM`を設定する。

## 変更履歴

- 2026-12-05: 初回登録
