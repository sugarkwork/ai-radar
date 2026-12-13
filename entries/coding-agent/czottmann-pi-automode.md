---
name: "pi-automode"
genre: "coding-agent"
url: "https://github.com/czottmann/pi-automode"
repo: "czottmann/pi-automode"
license: "MIT"
stars: 238
language: "TypeScript"
created: "2026-06-14"
updated: "2026-11-17"
forks: 50
open_issues: 34
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 51
size_kb: 375
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・対応環境は作者側の説明であり、実用性や再現性は未確認です。これはサンドボックスではなく、Piのユーザー権限を越える保護境界にはなりません。ユーザーが入力する `!` / `!!` のシェルコマンドも保護対象外です。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/GitTrend0x/status/2121498390328398194"]
fetched_at: "2026-12-13T23:25:52.520272+00:00"
---

# pi-automode

## 出来ること

- Piのエージェントによるツール呼び出しを実行前に検査し、権限拒否ルール、決定的な拒否チェック、または自動モード分類器の拒否判定に一致する操作を遮断する拡張機能です。READMEによると、ユーザーが入力する `!` / `!!` シェルコマンドは対象外で、サンドボックスでもありません。

## 目的・背景

- 自律的なエージェントのツール利用にガードレールを加える目的とされています。READMEは、拡張機能がPiのプロセス内で実行されるため、OSのセキュリティ境界として使わないよう説明しています。

## 依存関係

- README記載の対応環境はPiおよびOh My Pi (OMP) 18です。npmから導入する場合のパッケージ名は `@czottmann/pi-automode` です。

## 実行条件

- README記載の導入方法は `pi install npm:@czottmann/pi-automode` です。ローカルチェックアウトからは `pi install .`、1回の実行に限る場合は `pi -e ./extensions/auto-mode.ts` を案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Piで `pi install npm:@czottmann/pi-automode` を実行して導入します。セッション中は `/automode status` で状態を確認し、`/automode on` または `/automode off` で自動モードを切り替えます。これらはREADME掲載の手順で、実行確認はしていません。

## 変更履歴

- 2026-12-13: 初回登録
