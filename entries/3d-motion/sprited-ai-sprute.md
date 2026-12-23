---
name: "Sprute"
genre: "3d-motion"
url: "https://github.com/sprited-ai/sprute"
repo: "sprited-ai/sprute"
stars: 27
forks: 3
open_issues: 5
size_kb: 177348
language: "Python"
created: "2026-06-11"
updated: "2026-12-01"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 100
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2135613693043917194"]
fetched_at: "2026-12-23T06:34:01.696632+00:00"
---

# Sprute

## 出来ること

- 公式READMEによると、テキストプロンプトまたはキャラクター画像からキャラクターを生成し、8方向の画像とidle・walk・runなどのアニメーションを作成するCLIです。任意のGLBモーションを指定する手順も掲載されています。生成物は方向画像のPNG/WebPや、8方向を横並びにしたアニメーションWebPです。これらはREADMEに記載された機能で、独立した実用性評価ではありません。

## 目的・背景

- READMEでは、キャラクターやアニメーション素材を作る手間が、ゲーム世界に登場人物や敵などを追加する際の制約になりうるとして、生成工程をまとめて支援する目的を説明しています。これは作者による説明です。

## 依存関係

- READMEのセットアップ手順では、SpruteのセットアップがComfyUIとカスタムノードを導入し、モデルをダウンロードすると説明されています。既存のComfyUIモデルディレクトリを設定して再利用する方法もあります。

## 実行条件

- README記載の条件はPython 3.12以上とGPUで、NVIDIA CUDAでテストしたとのことです。キャラクターアニメーションはNVIDIA GeForce RTX 5090（32 GB VRAM）でもテストしたと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順に従い、仮想環境を作成してSpruteをインストールします。

```bash
uv venv
source .venv/bin/activate
uv pip install -e .
sprute setup
sprute create character --prompt "a knight in silver armor"
```

画像から始める場合は `sprute create character --image hero.png` を使います。`sprute create character` は生成、8方向化、idle・walk・runのアニメーションを一括して実行するとREADMEにあります。個別の工程では `sprute generate character --prompt "a knight" --name knight --seed 42`、`sprute turntable character --character knight`、`sprute animate character --character knight --motion run` を使用できます。出力サイズやフレーム数などの詳細はREADMEを参照してください。

## 変更履歴

- 2026-12-23: 初回登録
