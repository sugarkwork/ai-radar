---
name: "LingBot-World-V2"
genre: "video-gen"
url: "https://github.com/Robbyant/lingbot-world-v2"
repo: "Robbyant/lingbot-world-v2"
license: "unknown"
stars: 1922
forks: 151
open_issues: 10
size_kb: 9920
language: "Python"
created: "2026-07-08"
updated: "2026-09-10"
archived: false
commits_30d: 0
commits_90d: 7
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/heyrimsha/status/2124818450749239640"]
fetched_at: "2026-11-24T00:29:52.530021+00:00"
---

# LingBot-World-V2

> 出典の確認日時: 2026-11-24 00:29 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 画像とプロンプトを入力して動画を生成するモデル。READMEでは、因果推論による長時間の対話、一部モデルでのKVキャッシュを使ったフレーム単位の推論、行動やテキストによるイベントへの対応を説明している。作者はリアルタイム版について720p・60fpsを駆動できる応答速度を述べている。

## 目的・背景

- READMEによると、LingBot-World 2.0（LingBot-World-Infinityとも呼ばれる）は初代LingBot-Worldの更新版で、対話時間、応答速度、インタラクション要素、エージェント構成を改良したもの。

## 依存関係

- READMEはコードベースがWan2.2を基盤とすると説明し、PyTorch 2.4.0以上、requirements.txtの依存パッケージ、flash-attnのインストールを案内している。

## 実行条件

- README記載のローカル推論例では、14B causal-fastモデルの480P生成に8 GPU、1.3B causal-fastモデルの480P生成に4 GPUを使用する。1.3B配布物にDiT重みしか含まれない場合は、14B配布物のT5・VAE・tokenizerをassets_dirで指定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、PyTorch 2.4.0以上を用意してrequirements.txtとflash-attnをインストールする。READMEのモデル配布リンクから重みを取得し、掲載されているtorchrun generate.pyの例をモデルサイズとGPU数に合わせて実行する。モデルはHugging FaceおよびModelScopeの配布先が案内されている。

## 変更履歴

- 2026-12-05: 初回登録
