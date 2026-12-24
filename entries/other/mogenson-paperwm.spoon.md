---
name: "PaperWM.spoon"
genre: "other"
url: "https://github.com/mogenson/PaperWM.spoon"
repo: "mogenson/PaperWM.spoon"
license: "MIT"
stars: 1833
language: "Lua"
created: "2021-12-21"
updated: "2026-10-30"
forks: 89
open_issues: 22
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 326
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ruyi3699/status/2135841374020813299"]
fetched_at: "2026-12-24T01:25:10.580702+00:00"
---

# PaperWM.spoon

## 出来ること

- READMEでは、macOS向けのスクロール式タイル型ウィンドウ管理ツールとして説明されています。ウィンドウのフォーカス移動・並べ替え・サイズ調整、タイル表示への出し入れ、画面やSpaceの切り替えなどを設定したホットキーで操作できます。

## 目的・背景

- PaperWMに着想を得た、Hammerspoon用のSpoonプラグインです。ウィンドウをスクロール可能なタイル配置で管理します。

## 依存関係

- Hammerspoonが必要です。READMEには、SpoonをHammerspoonのSpoonsディレクトリへ配置する方法と、SpoonInstallを使う方法が記載されています。

## 実行条件

- macOS向けです。READMEのインストール手順では、システム設定の「Automatically rearrange Spaces based on most recent use」をオフにし、「Displays have separate Spaces」をオンにするよう案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/mogenson/PaperWM.spoon ~/.hammerspoon/Spoons/PaperWM.spoon` でSpoonを配置します。2. `~/.hammerspoon/init.lua` に `PaperWM = hs.loadSpoon("PaperWM")`、`PaperWM:bindHotkeys(...)`、`PaperWM:start()` を設定します。3. `bindHotkeys` に操作名とキー割り当てを記述します。READMEには既定の割り当てを使う `PaperWM:bindHotkeys(PaperWM.default_hotkeys)` の例もあります。

## 変更履歴

- 2026-12-24: 初回登録
