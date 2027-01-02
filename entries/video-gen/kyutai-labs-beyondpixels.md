---
name: "Beyond Pixels: Grounding Video World Models with State-Centric Information"
genre: "video-gen"
url: "https://github.com/kyutai-labs/beyondpixels"
repo: "kyutai-labs/beyondpixels"
license: "MIT"
stars: 5
language: "Python"
created: "2026-12-06"
updated: "2026-12-07"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 14247
archived: false
flags: ["unverified"]
risk_notes: "コードはMIT、モデルとデータはCC BY-NC-SA 4.0。Rocket League関連コンテンツの商用利用にはEpic Gamesの別途許可が必要とREADMEに記載。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2130248527372534087"]
fetched_at: "2027-01-02T01:52:49.817885+00:00"
---

# Beyond Pixels: Grounding Video World Models with State-Centric Information

## 出来ること

- Rocket LeagueとViZDoomを対象に、動画のみのVWM、ゲーム状態から遷移を予測してフレームを描画するSCWM、動画と状態を同時生成するDSWMを比較する。READMEは、ゲーム状態を動画と併用すると同規模の動画のみモデルより良いフレームを生成できたこと、状態注釈が全動画の10%でも全件注釈に近い性能だったことなどを報告している。これらはリポジトリ作者による実験報告。

## 目的・背景

- ゲーム画素だけでなく、位置や速度などの構造化されたゲーム状態を使って対話型動画世界モデルを構築する方法を研究する。READMEによるとRocket Leagueの状態は117個の数値で表現でき、状態遷移の予測に必要なモデル規模と動画描画コストを分けて検討している。

## 依存関係

- Pythonパッケージ管理にuv、ffmpegの提供にpixiを使う。動画モデルは重みを同梱しない凍結DINOv3 ViT-L/16エンコーダーを利用し、Metaから重みを別途取得してDINOV3_WEIGHTS_DIRを設定する。

## 実行条件

- READMEのセットアップ例はPython 3.12。pixi install、uv sync --all-packages、pixi shellの後にuv runでコマンドを実行する。RoLeSynthのデータ生成例はGPU不要と明記されている。チェックポイントの例はdevice="cuda"を指定している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: リポジトリをcloneし、pixi installとuv sync --all-packagesを実行。pixi shellでffmpegのライブラリをPATHに追加し、動画モデルを使う場合はDINOv3重みを別途取得してDINOV3_WEIGHTS_DIRを設定する。モデルの取得キー一覧はuv run python -m training.hub --listで確認できる。RoLeSynthの例はuv run python -m rlsynth gen out/ --game-profile all_normal --n 10。

## 変更履歴

- 2027-01-02: 初回登録
