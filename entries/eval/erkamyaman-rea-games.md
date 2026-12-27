---
name: "rea-games"
genre: "eval"
url: "https://github.com/erkamyaman/rea-games"
repo: "erkamyaman/rea-games"
license: "MIT"
stars: 952
language: "JavaScript"
created: "2026-11-25"
updated: "2026-12-27"
forks: 199
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 52706
archived: false
flags: ["unverified"]
risk_notes: "検証実績と対応ポートの記述はリポジトリREADMEによる。独立した実機検証は行っていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131615027337506867"]
fetched_at: "2026-12-27T11:59:07.321554+00:00"
---

# rea-games

## 出来ること

- 元ゲームを変更せずに実行し、入力・各ステップ後の状態・乱数列を記録する。記録から作成したGAME.mdの挙動仕様に沿って別エンジンで再実装し、各記録状態と乱数利用が一致するか検証する。最初に見つかった差分をパス付きで表示する。

## 目的・背景

- 元ゲームのルール、フレーム内の処理順、定数、元ゲームのバグを含む挙動を記録し、別の実装が同じ挙動を再現するか確認することを目的としている。READMEにはWeb、Godot、Rust (Bevy)、Unityなどのポート例が記載されている。

## 依存関係

- READMEのCI検証例ではNode.js、Godot 4.4.1、cargo、.NET SDKを使用。外部ポートは、traceを含まないケースをstdinから読み込み、{trace, tapeUsed}を出力する形式と説明されている。

## 実行条件

- README記載のCLI例は `node bin/rea-games.mjs verify all`。再実装側は記録された乱数を使用し、すべての記録状態を一致させる必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、リポジトリ内で `node bin/rea-games.mjs verify all` を実行する。任意のポートを照合する場合は、ケースをstdinから読み込んでtraceと使用乱数数を出力するプログラムを用意する。

## 変更履歴

- 2026-12-27: 初回登録
