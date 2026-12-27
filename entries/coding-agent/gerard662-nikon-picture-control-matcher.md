---
name: "Nikon Picture Control Matcher"
genre: "coding-agent"
url: "https://github.com/gerard662/nikon-picture-control-matcher"
repo: "gerard662/nikon-picture-control-matcher"
license: "MIT"
stars: 71
language: "Python"
created: "2026-11-16"
updated: "2026-11-16"
forks: 9
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 22
archived: false
flags: ["unverified"]
risk_notes: "作者は実験的な共有物で保証なしと記載。NP3の制御範囲により一致は近似で、結果はチャート・照明・カメラに依存する。実用性・再現性は独立確認していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2124827890927734997"]
fetched_at: "2026-12-27T12:16:56.680518+00:00"
---

# Nikon Picture Control Matcher

## 出来ること

- 参照画像の見た目に近づけるNikon Flexible Color Picture Control（.NP3）を作るClaude Codeスキル。READMEでは、同じ色チャートを同じ照明下でNikonと参照カメラで撮影し、Nikon RAWをNX Studioのレンダリングで処理してチャートの色パッチを比較、プロファイル設定を調整すると説明している。

## 目的・背景

- 色チャートの測定に基づき、Nikonカメラ用ピクチャーコントロールを参照ルックに近づける実験的なツール。READMEにはFujifilmのフィルムシミュレーションが例として挙げられている。作者は一致が近似にとどまり、結果を自分の写真で確認するよう案内している。

## 依存関係

- README記載の依存関係はPython 3、numpy、scipy、opencv-python、tifffile、およびインストール済みのNikon NX Studio。Nikonのソフトウェアはリポジトリに同梱されない。

## 実行条件

- macOSとNikon NX Studioが必要。Claude Code、色チャート、同じチャートを撮影した参照カメラ画像も必要。NX Studioのコマンドラインレンダリングは公式機能ではなく、更新後に動作しなくなる可能性があるとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順：同じ色チャートを両カメラで同じ照明下にて撮影する。`camera-match-test`フォルダを`~/.claude/skills/`へコピーし、Claude Codeにスキルを使うよう依頼する。スキルはNikon RAW（.NEF）をNX Studioのレンダリングで処理し、チャートの色パッチを比較して設定を調整し、番号付き`PICCONnn.NP3`を書き出す。カメラのカードへコピーして使う。

## 変更履歴

- 2026-12-27: 初回登録
