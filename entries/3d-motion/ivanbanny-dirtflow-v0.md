---
name: "Dirtflow"
genre: "3d-motion"
url: "https://github.com/IvanBanny/dirtflow-v0"
repo: "IvanBanny/dirtflow-v0"
license: "Apache-2.0"
stars: 2
language: "Python"
created: "2026-11-06"
updated: "2026-11-24"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 2800
archived: false
flags: ["unverified"]
risk_notes: "READMEでは学習用コーパスは再配布されないと説明されています。初回実行時にHugging Faceから9.3 GBの重み・モデル素材を取得します。実機での動作や生成品質は独立確認していません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2133132530224112121"]
fetched_at: "2026-12-26T02:58:56.238187+00:00"
---

# Dirtflow

## 出来ること

- テキスト指示とMinecraftワールドのブロック情報から、建築物の生成や選択領域の編集を行うモデルの実装・学習コードです。READMEによると、64×64×64のグリッドに選択範囲と周辺情報を載せ、構造生成とブロック状態生成の2段階で出力します。サンプラーは予測後に選択範囲外の元ブロックを戻します。

## 目的・背景

- 既存地形や建築物の一部を条件としてMinecraftの建築編集を行うため、TRELLIS 1.0のテキスト条件付きフローモデルをMinecraft向けに適応した研究プロジェクトです。READMEでは、出力をMinecraftのブロック状態分類に置き換え、階段の向きなどのプロパティを含む状態を予測すると説明しています。

## 依存関係

- README記載のサンプリング環境はPython 3.12とuvです。ロックファイルからCUDA 13.2対応のPyTorchを導入し、GPUサンプリングにはBF16対応が必要です。CPU実行ではFP32を使います。初回実行時にHugging Faceから9.3 GBの重み・モデル素材を取得します。

## 実行条件

- 選択領域は合計10,000セルまで、各軸58ブロックまでです。`--size`でX・Y・Z寸法を指定し、Y軸が上方向です。既存ワールド編集では、`before`、`observed`、`edit`の各64×64×64配列を持つNPZ入力を用意します。編集可能セルはすべて観測済みにする必要があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、リポジトリを取得し、Python 3.12の仮想環境に`uv sync --frozen --extra dev`で依存関係を導入した後、`python sample.py "a small stone cottage with a wooden roof" --size 20 20 20 --seed 42 --output outputs/cottage.voxel`を実行します。既存ワールド編集用NPZの作成方法と、`--task repair`や`--task material_only`の例もREADMEにあります。

## 変更履歴

- 2026-12-26: 初回登録
