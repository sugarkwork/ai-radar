---
name: "AMoMo"
genre: "3d-motion"
url: "https://github.com/Inception3D/AMoMo"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。0.35秒は著者の報告値で、測定条件は添付READMEに記載がない。投稿にある重みのCC-BY-4.0は添付READMEでは確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "Inception3D/AMoMo"
stars: 25
forks: 1
open_issues: 0
size_kb: 5139
language: "Python"
created: "2026-12-06"
updated: "2026-12-18"
archived: false
license: "unknown"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Machinedelusion/status/2134130852829306911"]
fetched_at: "2026-12-22T14:26:45.125490+00:00"
---

# AMoMo

## 出来ること

- RGB画像1枚と指示から接触と実空間の3D運動を予測すると著者は説明している。付属例を3Dビューアで探索でき、接触情報の有無を分けた評価手順もある。

## 目的・背景

- 画像と指示を入力とする世界運動モデルの研究実装。READMEは予測時間を0.35秒と報告している。

## 依存関係

- READMEの導入手順ではConda、Python 3.12、PyTorch 2.7.1（cu128配布先）を使用する。Wan2.2-TI2V-5B-DiffusersとAMoMoチェックポイントが必要。3D表示にはviserを使用する。

## 実行条件

- 重みをckpt/に配置して推論デモを起動する。学習例はtorchrunで8プロセスを指定する。GPUメモリや対応OSの最低条件は添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. git clone https://github.com/Inception3D/AMoMo.git && cd AMoMo
2. conda create -n amomo python=3.12 pip -y
3. conda activate amomo
4. python -m pip install torch==2.7.1 --index-url https://download.pytorch.org/whl/cu128
5. python -m pip install -e .
6. python scripts/download_weights.py
7. python amomo/demo.py --port 8080
8. ビューアのパネルでmug-green、drawer、laptopを切り替える。

## 変更履歴

- 2026-12-22: 初回登録
