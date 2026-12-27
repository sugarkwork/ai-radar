---
name: "xsheet-studio"
genre: "video-gen"
url: "https://github.com/lovemage/xsheet-studio"
repo: "lovemage/xsheet-studio"
license: "MIT"
stars: 42
language: "Python"
created: "2026-11-27"
updated: "2026-12-25"
forks: 11
open_issues: 0
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 23
size_kb: 211807
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、Gemini API関連コマンドは現時点で模擬応答のみで確認されている。アニメーション品質、再現性、性能に関するREADMEの説明は作者の記述であり、独立した実測結果としては確認していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131252640776626374"]
fetched_at: "2026-12-27T20:32:33.912745+00:00"
---

# xsheet-studio

## 出来ること

- AIで作成した静止画や音声を使い、コードで動きを付ける2Dアニメーション編集ツール。レイヤーの位置・大きさ・前後順、照明、カメラ移動、動作タイミングを調整できるとREADMEに記載。音声の音量から口形をフレームごとに算出する機能、テンプレート切替、MP4出力、分層主持人や連続動作表の生成機能も説明されている。

## 目的・背景

- 作者は、動画生成モデルで長い会話劇などを作る際に人物や背景の一貫性、小さな変更のやり直し、口形同期に課題があるとして、静止画素材をプログラムで動かす方式を提示している。これらの課題評価や効果はREADMEにおける作者の説明。

## 依存関係

- 基本利用はREADME記載のrequirements.txtをpipでインストールする手順。音声生成の任意コマンドはfal.ai MiniMax向けでFAL_KEYが必要。Nano Banana 3による画像生成コマンドはagyを使用すると記載。個別の依存パッケージや外部サービスの利用条件は、添付README本文からは確認できない。

## 実行条件

- README記載の必要条件はPython 3.9以上、PATH上のffmpeg、Chrome・Edge・Firefoxのいずれか。Windowsではstart.batをダブルクリックする方法も記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例：`git clone https://github.com/lovemage/xsheet-studio.git`、`cd xsheet-studio`、`pip install -r requirements.txt`、`python -m xsheet serve examples/milk-tea`。独自プロジェクトは`python -m xsheet new my-scene`で作成し、素材とproject.jsonを用意した後、`build`、`validate`、`render`、`serve`の順に進める手順が掲載されている。

## 変更履歴

- 2026-12-27: 初回登録
