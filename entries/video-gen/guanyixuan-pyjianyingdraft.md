---
name: "pyJianYingDraft"
genre: "video-gen"
url: "https://github.com/GuanYixuan/pyJianYingDraft"
repo: "GuanYixuan/pyJianYingDraft"
flags: ["unverified"]
risk_notes: "READMEによると自動書き出しはWindowsの剪映6以下に限定される。新版のテンプレートは追加の読み取り器が必要になる場合がある。CapCut版は別プロジェクト。"
stars: 5334
forks: 767
open_issues: 45
size_kb: 4656
language: "Python"
created: "2024-07-17"
updated: "2026-10-14"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 6
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/okapi_fukugyo/status/2134442597364228376"]
fetched_at: "2026-12-21T13:49:36.008744+00:00"
---

# pyJianYingDraft

## 出来ること

- READMEでは、Pythonで剪映の草稿を生成し、動画・画像・音声・テキスト・SRT字幕を配置できると説明。キーフレーム、フィルタ、トランジション、テンプレートの素材置換にも対応するとしている。

## 目的・背景

- 動画編集用の草稿をプログラムから組み立て、既存テンプレートを再利用するためのライブラリ。書き出しには剪映が必要。

## 依存関係

- pipでインストール可能。自動書き出しにはuiautomationを使用。明文でないテンプレートを読み込む場合は追加のfallback_loaderが必要になることがある。

## 実行条件

- README推奨はPython 3.8または3.11。Linux/macOSでは草稿生成とテンプレート操作が可能とされる。書き出しはWindows版剪映が必要で、UI自動操作は剪映6以下に限定される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install pyJianYingDraft` を実行する。
2. 剪映の設定で草稿フォルダーの位置を確認する。
3. リポジトリの `demo.py` にある `<你的草稿文件夹>` をその位置に置き換えて実行する。
4. 剪映で `demo` 草稿を開き、タイムラインを確認する。必要なら草稿一覧を更新する。

## 変更履歴

- 2026-12-22: 初回登録
