---
name: "porism"
genre: "eval"
url: "https://github.com/yusuftayman/porism"
repo: "yusuftayman/porism"
license: "MIT"
stars: 35
language: "JavaScript"
created: "2026-12-18"
updated: "2026-12-20"
forks: 2
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 1889
archived: false
flags: ["unverified"]
risk_notes: "実機での再現性は未確認。READMEではCodexのモデル作成工程は未完了、CursorとOpenCodeは未テストとされる。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2134879782068171122"]
fetched_at: "2026-12-21T07:21:57.112365+00:00"
---

# porism

## 出来ること

- TLA+、Lean 4、ルール表で業務規則をモデル化し、通常のテストランナーで実コードを検査する。モデルと生成物のハッシュ照合、負の対照、既知の違反の管理を扱う。

## 目的・背景

- コードと期待値を同じエージェントが作成すると、同じ誤りを共有する可能性がある。READMEは文書、課題、呼び出し元、既存テストから期待動作を得る方針を説明する。

## 依存関係

- Java 17以上、tla2tools.jar、モデルごとに固定されたLean 4、Node.js 20以上、Python 3.9以上、git、rsync、コーディングエージェント。LeanではMathlibを使用しない。

## 実行条件

- 対象リポジトリのテストとリンターが新規チェックアウトから各1コマンドで実行できること。READMEではJava 21とNode.js 22の利用例を示す。エージェントの変更権限を伴う実行は専用のworktreeで行う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `cd examples/shop && npm ci` を実行し、`npm test` で例のテストを確認する。続いて `node formal/tools/model-sync.mjs check` を実行する。TLCの確認には `TLA2TOOLS=/path/to/tla2tools.jar sh formal/checkout/run.sh`、Leanの確認には `PATH=$HOME/.elan/bin:$PATH sh formal/coupon-code/run.sh` を使う。READMEの期待結果は351件成功、2件の既知の失敗、同期チェック成功。

## 変更履歴

- 2026-12-22: 初回登録
