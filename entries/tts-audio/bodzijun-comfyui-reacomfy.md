---
name: "ComfyUI-ReaComfy"
genre: "tts-audio"
url: "https://github.com/Bodzijun/ComfyUI-ReaComfy"
repo: "Bodzijun/ComfyUI-ReaComfy"
license: "MIT"
stars: 4
language: "Python"
created: "2026-11-26"
updated: "2026-12-22"
forks: 1
open_issues: 0
commits_30d: 34
commit_cadence: "daily"
commits_90d: 45
size_kb: 1258
archived: false
flags: ["unverified"]
risk_notes: "添付READMEはZONOS3 Speech Editの説明途中で終わっており、その機能の残りは確認できない。音声処理の効果に関する記述はREADMEの説明であり、独立した実測結果ではない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/aiaicreate/status/2126207196639985785"]
fetched_at: "2027-01-01T05:23:49.525969+00:00"
---

# ComfyUI-ReaComfy

## 出来ること

- ComfyUIのカスタムノードから、アクティブなREAPERプロジェクトと音声・MIDI・テキスト・動画を交換する。READMEには音声分離、音声強調、帯域拡張、音声編集、ZONOS3-Miniによる音声合成などのノードが記載されている。

## 目的・背景

- REAPER側のスクリプトとComfyUI側のノードで素材を受け渡し、処理結果をREAPERのタイムラインへ戻す構成。READMEはこのリポジトリをReaComfyのComfyUI側として説明している。

## 依存関係

- 手動導入ではComfyUIを実行するPython環境にrequirements.txtをインストールする。READMEによると、一部ノードは追加モジュールを初回実行時にComfyUIのPython環境へ導入し、ZONOS3は独自環境を構築する。モデル重みも対象ノードの初回利用時に取得される。

## 実行条件

- READMEにはWindows、macOS、Linuxで動作するとある。ComfyUIが必要。ノードごとに追加モジュールやモデルの初回取得があり、ZONOS3の自動設定は独自のPython 3.12とPyTorch環境、約9 GBの重みを使うと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI-ManagerまたはComfy Registryで「ReaComfy」を検索してインストールする。手動の場合はComfyUI/custom_nodesでリポジトリをcloneし、ComfyUIを実行するPythonでrequirements.txtをインストールしてからComfyUIを再起動する。

## 変更履歴

- 2027-01-01: 初回登録
