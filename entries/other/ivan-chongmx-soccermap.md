---
name: "SoccerMap"
genre: "other"
url: "https://github.com/ivan-chongmx/SoccerMap"
repo: "ivan-chongmx/SoccerMap"
license: "unknown"
stars: 55
language: "Python"
created: "2026-12-11"
updated: "2026-12-15"
forks: 12
open_issues: 0
commits_30d: 33
commit_cadence: "daily"
commits_90d: 33
size_kb: 49190
archived: false
flags: ["unverified"]
risk_notes: "README記載のAUC 0.885などは作者による報告で、独立した再測定ではありません。データセットはHugging Face上で利用規約への同意とログインが必要です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/tokufxug/status/2133021716561772903"]
fetched_at: "2026-12-26T05:56:56.663280+00:00"
---

# SoccerMap

## 出来ること

- 実際のサッカー映像に、ボール保持、ピッチコントロール、チーム形状、モメンタムを同期表示します。選手をクリックすると、距離・パス・プレス等の累計、ヒートマップ、パスマップを表示します。ボールアクション後10秒以内にシュートが起きる確率を推定し、その確率の変化をxTとして算出します。READMEによると画面表示に試合の未来情報は使わず、選手位置はデータセットのラベルを使い、コンピュータビジョンは使用しません。

## 目的・背景

- 作者は、実試合映像の上にライブのサッカー分析を重ね、各選手の情報を映像フレームに追従させる目的で作成したと説明しています。SoccerTrack v2の10試合を用いたPython処理パイプラインを含みます。README記載のモデル評価は、6試合で学習、2試合で調整、未使用の2試合でテストした作者報告です。

## 依存関係

- READMEに記載された主要技術はPython、pandas、LightGBM、scikit-learn、OpenCV、プレイヤー表示用のJavaScriptです。実行にはrequirements.txtの依存パッケージをインストールします。

## 実行条件

- Python 3.14、ffmpeg、約65 GBの空きディスク容量が必要とREADMEにあります。データセットはHugging Faceで利用条件に同意し、hf auth loginでログインして取得します。ブラウザー表示はChromeで開く手順が示され、他ブラウザーでは未テストとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 仮想環境を作成して有効化し、`pip install -r requirements.txt`、`python -m src.download --split all`を実行します。次にconfig.yaml記載の10試合それぞれで`python -m src.ingest --match <match_id>`を実行し、READMEの例に沿ってsmooth、frame_stats、features、train_shot_model、threat、player_stats、charts、export_webの各モジュールを実行します。最後に`web/index.html`をChromeで開きます。デモ用クリップの生成はゴールごとに約3.5分とREADMEに記載されています。

## 変更履歴

- 2026-12-26: 初回登録
