---
name: "ZeroHook"
genre: "other"
url: "https://github.com/GS-ZeroHook/ZeroHook"
repo: "GS-ZeroHook/ZeroHook"
license: "GPL-3.0"
stars: 1670
language: "PowerShell"
created: "2026-11-26"
updated: "2026-12-30"
forks: 58
open_issues: 5
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 84907
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるAssassin’s Creed ValhallaのFPS値は入力本文が途中で切れており、READMEのベンチマーク記載との条件一致を確認できない。FPS向上などの効果は作者の説明・測定として扱い、独立実測とは区別する。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2130222614589120764"]
fetched_at: "2027-01-02T01:37:15.714285+00:00"
---

# ZeroHook

## 出来ること

- 公式READMEによると、実行中のゲームやプログラムに読み込まれたhook DLLをライブ表示し、第三者overlay DLLやVulkan implicit layer、Xbox Game Barのcaptureなどをブロックする機能を備える。FPS・frame timeの測定機能や、変更を戻す機能も説明されている。FPSやフレームペーシングへの効果は作者の説明・ベンチマークであり、独立実測ではない。

## 目的・背景

- ゲーム実行中にoverlayやバックグラウンドアプリが行うhook・処理を見つけて制御し、ゲーム環境の調査や調整に使うWindowsユーティリティ。

## 依存関係

- 公式READMEはPowerShell utilityと説明している。追加の依存関係は添付READMEの確認範囲では不明。

## 実行条件

- 公式README記載の対象OSはWindows 10およびWindows 11。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのQuick Startに従ってGitHub Releasesから入手し、起動後にBloat & Overlay BlockerやLive DLL Hooksなどの機能を利用する。変更を戻す場合はUndo Everythingの手順を使う。具体的なクリック手順は添付README本文に含まれていない。

## 変更履歴

- 2027-01-02: 初回登録
