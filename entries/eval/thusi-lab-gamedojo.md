---
name: "GameDojo"
genre: "eval"
url: "https://github.com/THUSI-Lab/GameDojo"
repo: "THUSI-Lab/GameDojo"
license: "unknown"
stars: 31
language: "Python"
created: "2026-11-22"
updated: "2026-12-18"
forks: 3
open_issues: 1
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 18
size_kb: 217
archived: false
flags: ["unverified"]
risk_notes: "コードは非商用の科学研究向けライセンス。ゲーム本体と知的財産は各権利者に属する。全環境バンドルはGitHubチェックアウトに含まれず、README記載のHugging Faceデータセットから取得する。環境ごとの追加条件や必要な計算資源はREADMEの範囲では確定できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131396084962361473"]
fetched_at: "2026-12-27T17:17:18.376695+00:00"
---

# GameDojo

## 出来ること

- 20ゲーム環境の120ボス戦を対象に、対話エージェントを評価できる。computer-useとsemantic actionのインターフェース、および推論中もゲームが進むreal-timeと、推論中に時間を止めるtime-pausedの実行方式を備える。README記載の公開データセットは44,509エピソード、合計604.69時間。

## 目的・背景

- 行動の抽象度や時間制約がゲームエージェントの性能に与える影響を調べるベンチマーク。時間停止で良い行動を選べるかを評価し、リアルタイム実行で推論遅延がある状況の性能も評価できる。これはREADMEに記載された設計目的であり、独立した性能検証を示すものではない。

## 依存関係

- READMEのセットアップ手順ではPython 3.12、Node.js（共有Webゲームのsymbolic observation利用時）、environments/requirements-games.txt、huggingface_hub==1.30.0、PlaywrightのChromiumを使用する。MinecraftのRGB描画にはOpenGLコンテキストが必要。PPO例ではstable-baselines3==2.9.2を追加インストールする。

## 実行条件

- GitHubチェックアウトは共有Pythonインターフェースと評価ハーネスを提供する。対応するゲーム実行環境はdownload_environments.pyで固定リビジョンのHugging Face環境バンドルから取得する。モデル評価ではOpenAI互換チャットエンドポイントと配信済みの視覚言語モデルを指定でき、キーが必要なエンドポイントではOPENAI_API_KEYを設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に沿って、リポジトリをcloneし、Python 3.12の仮想環境を作成して有効化する。`python -m pip install -r environments/requirements-games.txt 'huggingface_hub==1.30.0'`、`python download_environments.py`、`python -m playwright install chromium`を実行する。モデル接続前のハーネス確認例は`python environments/run_model.py --case doom/cyberdemon --tier normal --policy noop --max-steps 1`。

## 変更履歴

- 2026-12-27: 初回登録
