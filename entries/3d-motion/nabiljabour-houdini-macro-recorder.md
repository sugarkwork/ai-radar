---
name: "Macro Recorder for Houdini"
genre: "3d-motion"
url: "https://github.com/NabilJabour/houdini-macro-recorder"
flags: ["unverified"]
risk_notes: "作者はHoudini 22.0のWindows環境でテストしたと記載。以前の対応候補バージョン、Linux、macOSでの動作は作者も未確認。"
repo: "NabilJabour/houdini-macro-recorder"
stars: 0
forks: 0
open_issues: 0
size_kb: 32000
language: "Python"
created: "2026-12-17"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 10
commits_90d: 10
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/VFXDESK/status/2135253336777798102"]
fetched_at: "2026-12-23T22:49:24.815487+00:00"
---

# Macro Recorder for Houdini

## 出来ること

- Houdiniのネットワーク編集を記録し、指定した類似ネットワークへ適用する。READMEによると、ノードの置換・挿入・削除、配線やパラメータの変更、相対値の加算に対応する。適用は1回のUndoで戻せる。曖昧な一致は変更せずログに残す。マクロを保存して別シーンで再利用できる。キーフレーム、追加したスペアパラメータ、ロックされたHDA内部の編集には制限がある。

## 目的・背景

- 同じ構造のGEOやサブネットを多数編集する際、手作業で行った変更の前後の差からルールを作り、対象ごとの設定を考慮して適用するためのツール。

## 依存関係

- READMEではHoudini付属のAPIを使うPython実装と説明。追加パッケージ、GPU、ネットワーク接続は不要とされる。

## 実行条件

- 作者のテスト環境はWindowsのHoudini 22.0。Python 3とPySide6を備える20.5以降の旧版、Linux、macOSは動作する可能性があるが未テスト。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを配置し、HoudiniのWindows > Python Shellで `import runpy; runpy.run_path(r"D:/tools/macro_recorder/install.py")` を実行する。パスは配置先に合わせる。
2. Macro Recorderを開き、Recordを押して1か所を編集する。
3. Stopを押し、ログを確認する。
4. 対象をTargetsへドラッグするか、選択してAdd selectedを押す。
5. Runで適用する。必要ならCtrl+Zで全体を戻す。再利用する場合はSave...で保存する。

## 変更履歴

- 2026-12-23: 初回登録
