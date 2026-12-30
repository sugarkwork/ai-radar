---
name: "Keshin2D（化身 2D）"
genre: "other"
url: "https://github.com/rotejin/Keshin2D"
flags: ["unverified"]
risk_notes: "自分のキャラクターを作る手順は、READMEによると手順書を直した後に新しいキャラクターで最初から通し直しておらず、再現性は未確認です。OBSブラウザソース上の動作も未確認です。"
repo: "rotejin/Keshin2D"
stars: 382
forks: 37
open_issues: 2
size_kb: 95455
language: "Python"
created: "2026-11-25"
updated: "2026-12-09"
archived: false
license: "MIT"
commits_30d: 11
commits_90d: 43
commit_cadence: "weekly"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/aiaicreate/status/2125861091175694633"]
fetched_at: "2026-12-30T16:15:21.815323+00:00"
---

# Keshin2D（化身 2D）

## 出来ること

- READMEによると、パーツに分けた絵をWebGL2でメッシュ変形し、顔の向き・視線・まばたき・表情・口・髪や飾りの揺れをブラウザで描画します。マウス・Webカメラ・自動演技で動かせ、表情、手の身ぶり、演技、チビへの変身、OBS向け透過表示、合図による操作に対応すると説明されています。画像1枚から新しいキャラクターを作る手順も含まれます。

## 目的・背景

- キャラクターの絵をブラウザで動かす2Dアバターを提供し、専用モデリングソフトなしで、絵1枚から独自モデルを作れるようにするプロジェクトです。READMEでは、同梱モデルのうちチワちゃんを絵1枚からこのリポジトリの道具と手順で作成したと説明しています。

## 依存関係

- 同梱モデルを動かす場合はPython 3.8以上とWebGL2対応ブラウザが必要です。READMEではChrome・Edgeを確認済みとし、Firefox・Safariは未確認としています。自分のキャラクターを作る場合は別途、Python 3.10以上とnumpy・opencv-python・pillow、Node.js 22以上、画像生成ができるCodex CLI（OpenAIの契約が必要）、Claude CodeなどのAIコーディングエージェント、Real-ESRGANが必要と記載されています。Real-ESRGANにはVulkan対応GPUが必要です。

## 実行条件

- READMEではWindowsで作成・実動作確認済み、macOS・LinuxではGitHub Actionsの画面なし・GPUなしのChrome環境で起動と表示・操作の検査を確認済みとしています。実機のmacOS・Linux画面での確認は未実施です。同梱モデルは`start.bat`、`./start.sh`または`python tools/serve.py`でローカルサーバーを起動してブラウザで表示します。自分のモデルを作る手順は、準備後にAIコーディングエージェントへ`partsgen/MASTER_PROMPT.md`を渡し、キャラクター画像の場所と名前を指定し、案内される3か所で確認する流れです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得して展開し、Windowsでは`start.bat`、macOS・Linuxでは`./start.sh`、または各OSで`python tools/serve.py`を実行します。独自キャラクターの作成は`partsgen/README.md`に従って必要な環境を準備し、AIコーディングエージェントをリポジトリ内で開いて`partsgen/MASTER_PROMPT.md`の指示を使います。READMEによると、画像の場所と英数字の名前を指定し、基準絵・髪のデザイン案・動かした感触を確認します。

## 変更履歴

- 2026-12-30: 初回登録
