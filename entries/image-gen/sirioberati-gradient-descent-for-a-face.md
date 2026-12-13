---
name: "Gradient Descent for a Face"
genre: "image-gen"
url: "https://github.com/sirioberati/gradient-descent-for-a-face"
repo: "sirioberati/gradient-descent-for-a-face"
license: "unknown"
stars: 117
language: "HTML"
created: "2026-11-11"
updated: "2026-11-11"
forks: 32
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 69918
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、CUDA経路は未テストです。学習はM3 Proで構築・テストされ、フル実行は約1時間と報告されていますが、独立した実行確認はありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/ai_hakase_/status/2121468923405046105"]
fetched_at: "2026-12-13T18:22:58.898663+00:00"
---

# Gradient Descent for a Face

## 出来ること

- READMEでは、1枚の写真を目標に、位置・大きさ・角度・色・強さを持つブロブを描画し、誤差が小さくなるよう勾配降下法で調整する仕組みを説明しています。学習済みの記録をWebGLページで再生できます。3D回転表示の深度はブロブから学習したものではなく、単一写真からDepth Anything V2 Smallが推定するとREADMEに記載されています。

## 目的・背景

- READMEによると、単一写真をコードで描画するブロブの集合として再現するプロジェクトです。作者の記述では、拡散モデルや画像生成器を使わず、1枚の写真に対する勾配降下法の学習ループを示しています。

## 依存関係

- READMEには、学習にはPython 3.10以上と、リポジトリ内のrequirements.txtによる依存関係のインストールが必要とあります。PyTorchを使う手書きの2D Gaussian splat rendererとAdam optimizerが記載されています。個々の依存パッケージのバージョンは提示されたREADME本文では確認できません。

## 実行条件

- README記載の再生手順は、リポジトリのルートで `python3 -m http.server 5793` を実行し、ブラウザーからページを開く方法です。ファイルを直接開く方法（file://）ではデータ取得ができないと説明されています。学習はPython 3.10以上が必要で、NVIDIA GPU（CUDA）、Apple silicon GPU（MPS）、CPUから利用可能な最速デバイスを選ぶとのことです。READMEではM3 Proで構築・テストし、CUDA経路は未テストとしています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 記録済みの学習結果を再生するには、リポジトリのルートで `python3 -m http.server 5793` を実行し、ブラウザーでページを開きます。自分で学習する場合は、README記載の手順で仮想環境を作成し `requirements.txt` をインストールした後、`.venv/bin/python train_v2/train.py` を実行します。READMEによると学習結果は `train_v2/` の記録済み実行データを置き換えます。自分の写真を使う場合は `reference/sirio-portrait.webp` を差し替え、`train_v2/train.py` 上部のcrop設定を調整します。

## 変更履歴

- 2026-12-13: 初回登録
