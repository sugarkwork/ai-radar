---
name: "Pixel Atelier"
genre: "other"
url: "https://github.com/jinxingtaire/pixel-atelier"
repo: "jinxingtaire/pixel-atelier"
license: "MIT"
stars: 104
language: "Python"
created: "2026-11-22"
updated: "2026-11-22"
forks: 20
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 639
archived: false
flags: ["unverified"]
risk_notes: "新しいアクションの生成には、内蔵画像生成に対応したCodex CLIのインストールとログインが必要。READMEではCLIのモデルや画像生成方式の詳細は確認できない。ゲーム内でのキャラクターの見た目、攻撃範囲、打撃感は別途確認が必要と記載されている。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2136235476612726861"]
fetched_at: "2026-12-25T13:48:02.371023+00:00"
---

# Pixel Atelier

## 出来ること

- 参照画像をもとに、待機・奔走・閃身・連段・蓄力・跳躍・被弾・倒地の8種類の動作を制作する。逐次制作では各段階で再生し、フレーム時間と位置の調整、候補の比較ができる。托管モードでは8動作を順に生成し、各段階で一時停止、微調整、やり直しが可能。待機から選んだ1フレームを後続動作の基準にでき、既存の待機GIFの読み込み、原生ピクセル倍率でのプレビュー、命中・リリースフレームのマーキングにも対応する。透明GIF、PNGフレーム、スプライトシート、再生タイミング設定を書き出せる。

## 目的・背景

- 1枚のキャラクター参照画像からゲーム用アクション一式を作り、フレーム単位で調整して書き出すためのローカルアニメーション作業台。

## 依存関係

- Python 3.9以上。依存パッケージはリポジトリのrequirements.txtからインストールする。新しいアクションの生成には、内蔵画像生成に対応したCodex CLIが必要。

## 実行条件

- README記載の手順は、リポジトリをcloneし、仮想環境を作成・有効化して `python -m pip install -r requirements.txt` を実行後、`python bridge/server.py` を起動する方法。Windows PowerShellでは `.venv\Scripts\Activate.ps1` で仮想環境を有効化する。新しいアクションの生成にはCodex CLIのインストールとログインが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.9以上の環境でリポジトリをcloneし、仮想環境を作成・有効化して依存関係をインストールする。`python bridge/server.py` で起動し、READMEの「ローカル作業台」を開く。付属の女騎士サンプル8動作はそのまま再生・微調整・書き出しが可能。新しいアクションを生成する場合は、内蔵画像生成に対応したCodex CLIをインストールしてログインする。

## 変更履歴

- 2026-12-25: 初回登録
