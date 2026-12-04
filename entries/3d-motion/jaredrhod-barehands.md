---
name: "barehands"
genre: "3d-motion"
url: "https://github.com/jaredrhod/barehands"
repo: "jaredrhod/barehands"
license: "AGPL-3.0"
stars: 1137
language: "HTML"
created: "2026-08-15"
updated: "2026-08-30"
forks: 262
open_issues: 13
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 2690
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/awe0_io/status/2120103422565233136"]
fetched_at: "2026-11-28T11:28:01.217020+00:00"
---

# barehands

## 出来ること

- READMEによると、Webカメラで手を追跡し、画面上のノート、画像、3Dモデルをカードとしてジェスチャー操作する。ピンチで開閉・移動、両手で拡大縮小、フリックで投げる、2本指のドラッグで3Dモデルの分解表示を操作する。AIを接続すると、状態表示やカード提示を連携できる。

## 目的・背景

- READMEでは、ヘッドセット、コントローラー、手袋なしで、カメラ映像上に浮かぶカードを手で操作するインターフェースとして説明されている。AIから画面への提示を行うための「身体」としても利用できるとしている。

## 依存関係

- README記載では、手のトラッキングにGoogle MediaPipe、3D描画にthree.jsを使用し、どちらも初回実行時に公開CDNから読み込む。サーバーはPython標準ライブラリで動作すると説明されている。

## 実行条件

- README記載では、WebカメラとChromeが必要。Windowsではrun.bat、それ以外の案内ではpython3 server.pyで起動し、表示されたローカルページをChromeで開いてカメラ利用を許可する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone https://github.com/jaredrhod/barehands`、`cd barehands`、`python3 server.py`。Windowsでは`run.bat`を実行する。起動後、Chromeでローカルページを開き、カメラを許可する。

## 変更履歴

- 2026-12-04: 初回登録
