---
name: "jevmeter"
genre: "other"
url: "https://github.com/ChetasLua/jevmeter"
repo: "ChetasLua/jevmeter"
license: "MIT"
stars: 119
language: "Python"
created: "2026-09-17"
updated: "2026-09-17"
forks: 14
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 6205
archived: false
flags: ["unverified"]
risk_notes: "採点値はJevの確率であり、発言の事実確認を示すものではない。プリセットの精度や実行コストはREADME記載の作者報告で、独立した検証ではない。"
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/GitTrend0x/status/2121234250112389441"]
fetched_at: "2026-12-11T13:23:04.026847+00:00"
---

# jevmeter

## 出来ること

- 動画の音声を文字起こしし、各文をJevに問い合わせて採点する。ハイライト抽出と全編メーター表示の編集モードがあり、字幕・スコア表示・話者に合わせたカメラ演出・スコアボードを含む動画を書き出す。READMEは、表示されるメーターがJevの確率でありファクトチェックではないと明記している。

## 目的・背景

- 作者は、討論動画にJevの判定を重ねたことを開発のきっかけとして紹介している。READMEでは、話者ごとに同じ5つの質問を適用し、ハイライト選定には固定ルールを使ったと説明している。

## 依存関係

- Python 3.9以上、ffmpeg、TypeSafeのAPIキーが必要。音声認識にはApple Silicon向けのmlx-whisper、またはそれ以外向けのfaster-whisperを使う。動画URLの入力にはyt-dlpの追加インストールが必要。

## 実行条件

- README記載の簡易インストールはmacOSまたはLinux向け。手動インストール手順はWindowsを含む任意のOS向けで、Apple Siliconではmlx用、その他ではCPU用の追加依存関係を選ぶ。APIキーを設定してCLIを実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の簡易手順は、`git clone https://github.com/ChetasLua/jevmeter.git && cd jevmeter && ./install.sh` を実行し、インストーラーの案内に従ってAPIキーを入力する。続けて `source .venv/bin/activate` と `jevmeter` を実行し、動画を指定してプリセットを選ぶ。WindowsではREADMEの手動インストール手順を使う。

## 変更履歴

- 2026-12-11: 初回登録
