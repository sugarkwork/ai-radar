---
name: "JiT-World: Just-in-Time Worlds"
genre: "video-gen"
url: "https://github.com/TencentARC/JiT-World"
repo: "TencentARC/JiT-World"
stars: 133
forks: 8
open_issues: 0
size_kb: 5494
language: "Python"
created: "2026-12-14"
updated: "2026-12-16"
archived: false
license: "Apache-2.0"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/TheArthiAI/status/2135658040246538315"]
fetched_at: "2026-12-24T04:45:37.203403+00:00"
---

# JiT-World: Just-in-Time Worlds

## 出来ること

- 作者の説明では、コーディングエージェントが3D空間のオブジェクト位置・サイズ・軌道を指定し、投影した2Dボックス、最初のフレーム、テキスト、カメラ姿勢から検索した過去クリップを使って動画モデルが各ブロックを生成します。READMEには、ワールドの計画・記録、記録済みワールドのレンダリング、一括実行、探索中の3Dボックスワールド拡張、ライブ操作に追従する動画生成の5用途が記載されています。

## 目的・背景

- READMEでは、ユーザーが探索する場所に応じて新しい領域を生成し、操作の影響を保持しながら現在の視界外のワールドも更新するエージェント型ワールドモデルと説明されています。作者は、ボックス配置の生成は粗いメッシュ生成より少ないトークンと時間で行え、通常の動画から2Dボックストラックの学習ペアを得られると述べています。これらはREADME上の説明であり、独立した性能評価の結果は確認していません。

## 依存関係

- README記載の主要構成は、DeepSeekによるワールド構築、MiniMax-H3を基にしたGenerated History DMD動画モデル、JiT-World LoRAチェックポイントです。画像付きの一括実行例ではGPT ImageとOpenRouterを使います。依存関係の導入にはConda、Python 3.12、pip、FFmpeg（libx264を含むGPLビルド）が案内されています。Linux向けwheelはPyTorch 2.10.0とCUDA 12.8を使うと記載されています。

## 実行条件

- READMEの導入手順はConda環境を作成し、`requirements.txt`をインストールするものです。動画レンダリングにはMiniMax-H3のRef2VA重みとJiT-WorldのLoRAチェックポイントをダウンロードして設定し、GPU 1台では`processes: 1`、4台では`processes: 4`とする例があります。DeepSeekを使うワールド構築には`DEEPSEEK_API_KEY`が必要です。動画生成の一括実行例では`OPENROUTER_API_KEY`も設定します。重みが既にある場合は、Ref2VAの親ディレクトリと`lora.pt`のパスを設定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにある記録済みサンプルのレンダリング例は、設定ファイルを用意した上で`python jit_world.py render --recording examples/recordings/park-lavender-path --output runs/park-lavender-path --config config.json`を実行する手順です。生成動画は`runs/park-lavender-path/video/generated.mp4`に出力されます。独自の録画と画像を使う場合は`--recording`および`--first-frame`を指定します。

## 変更履歴

- 2026-12-24: 初回登録
