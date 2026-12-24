---
name: "Terraformer"
genre: "other"
url: "https://github.com/hawkins-m/terraformer-3d"
flags: ["unverified"]
risk_notes: "CUDAは未テストとREADMEに記載。掲載されたテスト・実行時間・環境での結果はREADMEの作者報告で、独立検証ではない。"
repo: "hawkins-m/terraformer-3d"
stars: 4
forks: 2
open_issues: 4
size_kb: 49272
language: "Python"
created: "2026-10-04"
updated: "2026-11-03"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 100
commit_cadence: "monthly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2135858001865032076"]
fetched_at: "2026-12-24T11:44:38.549651+00:00"
---

# Terraformer

## 出来ること

- 都市の道路・地区・ランドマークなどのレイアウトからBlenderのグレーボックスを作成し、カメラごとの制御パスをレンダリング。ComfyUIとFLUX.1-devでコンセプト画像を生成し、アセットを構築・配置してUnreal Engine 5.8のライティング済みシーンにするローカル向けパイプライン。

## 目的・背景

- 都市レイアウトからライティング済みのUnreal Engineシーンまでをつなぐことを目的とする。READMEでは、ComfyUIとオープンウェイトモデルを使い、ホストされたサービスやパートナー/APIノードを使わずローカルで動かす構成と説明している。

## 依存関係

- README記載の要件はPython 3.12、ComfyUI 0.24以降、Blender 4.2以降。Unreal Engine 5.8はインポート、都市構築、ルックシーンの工程で必要。必要モデルは約50 GBで、TRELLIS.2用に追加で18 GBが必要と記載。

## 実行条件

- READMEではLinux（Ubuntu 26.04で検証）を基本環境としている。WindowsはWSL2＋NVIDIA GPUがベータ、ネイティブWindowsもグレーボックス経路のみベータで、macOSは非対応。コンセプト画像生成には約24 GBのGPUメモリが目安。作者はROCm環境での実行を報告し、NVIDIA/CUDAは未テストとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例：`git clone https://github.com/hawkins-m/terraformer-3d.git && cd terraformer-3d && scripts/install.sh`でセットアップウィザードを起動。導入後は`ap setup`、`ap models download --required`、`ap doctor`、`ap comfy start`、`ap ui`の順に実行。UnrealやAIモデルを使わずグレーボックスだけ作る例は、`ap new my-project`、`ap site preset my-project grid`、`ap terrain roll my-project --preset coastal-plain --seed 1`、`ap site build my-project`。

## 変更履歴

- 2026-12-24: 初回登録
