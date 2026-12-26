---
name: "PlayCraft"
genre: "agent-framework"
url: "https://github.com/xt4d/PlayCraft"
repo: "xt4d/PlayCraft"
license: "MIT"
stars: 8
language: "Python"
created: "2026-11-19"
updated: "2026-12-08"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 2
size_kb: 40
archived: false
flags: ["unverified"]
risk_notes: "投稿文にある10作品のブラウザー版や、3段階のエージェント能力設定で学習効果を測定したという説明は、確認したREADMEでは裏付けられていません。投稿文のこれらの説明は未確認です。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2123914290109563055"]
fetched_at: "2026-12-26T05:33:09.391204+00:00"
---

# PlayCraft

## 出来ること

- 初期ゲームを繰り返しプレイするエージェントの経験を使い、初心者から熟達者への進行を意識してウェブゲームを改訂するフレームワークです。プレイヤーエージェントは画面を見て操作し、複数エピソードで目的に取り組みます。クラフターエージェントはその経験をもとにゲームを変更します。

## 目的・背景

- プレイヤーの判断や操作が上達したときに、ゲーム内でもより良い結果につながるよう進行を調整することを目指します。READMEでは、ゲームの進行を手作業で調整する時間を減らす背景が説明されています。

## 依存関係

- Python依存パッケージ、Playwright経由のChromium、Codex CLIが必要です。Chromiumの導入に失敗した場合は、既存のChromeまたはChromiumを`CHROME_PATH`で指定する手順もあります。

## 実行条件

- READMEはmacOSまたはLinuxでPython 3.11以降、Chromiumで利用可能なGPUを推奨しています。Bash互換シェルでセットアップし、ゲームのルートに`index.html`を用意します。初期ゲームの作成、workspace準備、反復実行のコマンド例が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリのルートで仮想環境を作成して有効化し、`python -m pip install -r requirements.txt`と`python -m playwright install chromium`を実行します。
2. Codex CLIをインストールし、README記載のコマンドでファイルベースの認証情報保存を設定します。
3. `index.html`を含む初期ゲームを用意し、`bash scripts/prepare_workspace.sh output/game`でworkspaceを作成します。
4. `bash scripts/playcraft_loop.sh output/game-workspace 0 3 60_000 720 540`の形式でループを実行します。引数はworkspace、開始・終了iteration、episodeごとの最大プレイ時間、描画幅、高さです。

## 変更履歴

- 2026-12-26: 初回登録
