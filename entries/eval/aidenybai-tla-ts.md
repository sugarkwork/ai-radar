---
name: "TLA-ts"
genre: "eval"
url: "https://github.com/aidenybai/tla-ts"
flags: ["unverified"]
risk_notes: "READMEの2.4倍という速度は作者による542モデルのベンチマーク報告。全入力での速度や検査の完全性は保証されない。公開パッケージの実行時Node.js要件はREADMEから確定できない。 GitHub APIでライセンスを確認できていません。"
repo: "aidenybai/tla-ts"
stars: 1355
forks: 39
open_issues: 101
size_kb: 223677
language: "TLA"
created: "2026-10-26"
updated: "2026-12-21"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/TiagerBao/status/2134559737723416748"]
fetched_at: "2026-12-21T07:02:06.843196+00:00"
---

# TLA-ts

## 出来ること

- TypeScript/JavaScriptの状態と操作をTLA+に変換し、モデル検査で違反を探す。TLA+仕様の検査やTLAPMによる証明もCLIから実行できる。

## 目的・背景

- 状態遷移を形式化し、複数回の操作で成立しなくなる条件を調べる。READMEのカウンター例では、incrementを3回呼ぶとcount < 3が成立しなくなる。作者は542件の適合性モデルでTLCが986.6秒、TLA-tsが403.3秒だったと報告している。

## 依存関係

- CLIはnpmのtlaパッケージとして案内されている。開発用ツールチェーンはNode 26とpnpmを使用。ベンチマーク再実行にはTLA2TOOLS_JARの設定が必要。

## 実行条件

- 入力はTypeScriptファイル、TLA+仕様、または証明付きTLA+モジュール。TLA+仕様では同じフォルダーの対応する.cfgを読み込む。別ファイルのTypeScriptモデルは[name].tla.tsと命名する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- counter.tsに `let count = 0; export const increment = () => { count += 1; }; export const small = () => count < 3;` を保存し、`npx tla counter.ts` を実行する。TLA+仕様は `npx tla Counter.tla`、証明は `npx tla tlapm Module.tla` で処理する。

## 変更履歴

- 2026-12-22: 初回登録
