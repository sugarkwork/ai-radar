---
name: "OpenDive"
genre: "agent-framework"
url: "https://github.com/sahilmahendrakar/opendive"
flags: ["unverified"]
risk_notes: "研究プレビュー。作者はM4 Pro・macOS 26でテストしたと報告している。87%は作者報告の成績。元投稿の3ミリ秒、16個の控件、比較モデルの成績、多段階課題の成績は添付READMEでは確認できない。オンラインモデルへの引き継ぎは任意で、既定では無効。"
repo: "sahilmahendrakar/opendive"
stars: 129
forks: 26
open_issues: 5
size_kb: 4144
language: "Python"
created: "2026-12-15"
updated: "2026-12-18"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135609285984104956"]
fetched_at: "2026-12-23T22:10:54.934466+00:00"
---

# OpenDive

## 出来ること

- 発話中にSpotifyを開く、音量を変更する、Finderの表示を切り替える、Notesに入力するなどの操作を行うとREADMEは説明する。送信、削除、Terminalでのコマンド実行などは事前確認を求める。

## 目的・背景

- Earlybirdが発話中の単語を認識し、Kingletが操作可能なタイミングと操作内容を選ぶ。操作はmacOS Accessibility経由。作者は未学習の画面に対する356コマンドで87%の成功率を報告している。

## 依存関係

- ソース実行にはPython 3.11以上、Git、uvを使用する。初回起動時にEarlybird、Kingletおよびベースモデル約4 GBを取得する。

## 実行条件

- Apple Silicon Mac、macOS 14以上。16 GBメモリ推奨。作者による使用量は約6 GB。マイク、アクセシビリティ、画面収録の権限が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub ReleasesからOpenDiveを取得して起動する。ソースから実行する場合は次の手順を使う。

```bash
git clone https://github.com/sahilmahendrakar/opendive && cd opendive
uv venv --python 3.12 && uv pip install -r requirements.txt
.venv/bin/python -m opendive
```

初回起動時に権限を許可する。⌃⌥を押している間だけ話す。⌃⌥ Spaceで待ち受けを切り替え、⌃⌥ Tで文字入力、Escを2回押して停止する。

## 変更履歴

- 2026-12-23: 初回登録
