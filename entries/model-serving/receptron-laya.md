---
name: "Laya"
genre: "model-serving"
url: "https://github.com/receptron/laya"
repo: "receptron/laya"
stars: 1144
forks: 94
open_issues: 5
size_kb: 722
language: "TypeScript"
created: "2026-09-19"
updated: "2026-10-17"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 6
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/GitTrend0x/status/2135729875768025555"]
fetched_at: "2026-12-23T22:26:34.858779+00:00"
---

# Laya

## 出来ること

- Node.js／TypeScriptから状態データと質問を渡し、choice（選択）、score（順序尺度）、noul（真偽の確率）を一度の推論で取得できる。READMEによれば、複数の質問をまとめて処理する。文章生成は行わない。回答確率をしきい値に使う場合、作者はanswer_confidenceを推奨している。

## 目的・背景

- Convai InnovationsのLayaをONNX Runtimeで実行するパッケージ。チケットの担当部署や緊急度の判定などを想定する。作者はPython参照実装およびJevのsystem_one APIと要求・応答形式が共通だと説明している。

## 依存関係

- 推論にはONNX Runtimeを使用する。READMEによれば実行時にPythonやPyTorchは不要。初回ロード時にHugging Faceから約1.7 GBのONNX重みを取得する。独自にONNXへ書き出す場合は別途Python環境とREADME記載のライブラリが必要。

## 実行条件

- Node.js 20以上。READMEではLinux、macOS、WindowsのCIを記載。作者の目安はモデル用RAM約2 GBと質問バッチ用の追加メモリ数百MB。重みは標準で ~/.cache/receptron-laya に保存され、LAYA_CACHEで変更できる。質問の選択肢は192トークン以内。モデルのライセンスはREADMEによればApache 2.0、パッケージはMIT。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install @receptron/laya` を実行する。
2. `import { Laya } from "@receptron/laya";` で読み込む。
3. `const laya = await Laya.load();` でロードする。
4. `await laya.systemOne({ subject: "Refund not received" }, { refund: { type: "noul", instructions: "Is this about a refund?" } })` のように質問し、戻り値の `answers.refund.noul` を参照する。
5. `await laya.close();` で終了する。

## 変更履歴

- 2026-12-23: 初回登録
