---
name: "paper-pixel-rts"
genre: "coding-agent"
url: "https://github.com/ChinaCaesar/paper-pixel-rts"
repo: "ChinaCaesar/paper-pixel-rts"
license: "unknown"
stars: 9
language: "JavaScript"
created: "2026-12-26"
updated: "2026-12-26"
forks: 2
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 33276
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・手順はリポジトリ作者の説明に基づき、独立した動作確認はしていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/dextune/status/2138138017655128133"]
fetched_at: "2026-12-30T06:28:06.206504+00:00"
---

# paper-pixel-rts

## 出来ること

- READMEによると、四方向の参照画像を高さごとに切り分けて水平スライスにし、ブラウザー上で積み重ねて回転・展開するピクセルアート風ユニットを作れる。リポジトリにはデモと、AIプログラミング助手向けのskillが含まれる。作者は3Dモデルを使わない方式と説明している。

## 目的・背景

- READMEは、紙片を積み重ねたようなユニット表現のデモとして紹介している。デモは固定スクリプトによる演出で、完全なゲームではないと明記されている。

## 依存関係

- skillで画像を生成するには画像生成ツールが必要。skillの手順ではPythonライブラリのPillowとNumPyをインストールする。

## 実行条件

- デモの実行にはNode.js 20.19以上が必要。Windowsではdemo/start.cmd、その他の環境では node demo/tools/serve.mjs を実行する手順がREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- skill/paper-pixel-units を ~/.claude/skills/（Claude Code）または ~/.codex/skills/（Codex）へコピーし、python3 -m pip install pillow numpy を実行する。画像生成ツールで四方向の参照画像を用意し、助手に「用 paper-pixel-units 做一辆防空车」のように依頼する。READMEの原理説明では、参照画像を高さで分割して下から積み、低解像度で描画して整数倍に拡大する。

## 変更履歴

- 2026-12-30: 初回登録
