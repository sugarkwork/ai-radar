---
name: "Tiny Arithmetic Transformer (P5)"
genre: "other"
url: "https://github.com/theodorDiaconu/tiny-arithmetic-transformer"
repo: "theodorDiaconu/tiny-arithmetic-transformer"
license: "unknown"
stars: 2
language: "Python"
created: "2026-12-25"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 368
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、対応環境としてPython 3.12とPyTorchを案内し、参照実行にはPyTorch 2.5.1を使用したとしています。ライセンスは確認できません。README記載の6,955件一致は特定のテストケースでの結果であり、全入力の正しさを保証しません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/twryunosuke/status/2137023607025070590"]
fetched_at: "2026-12-27T10:11:07.110572+00:00"
---

# Tiny Arithmetic Transformer (P5)

## 出来ること

- 最大100桁の非負整数について、加算、減算、乗算、除算、平方、立方、平方根を計算します。除算の循環小数表示や、指定した桁数での小数出力にも対応するとREADMEに記載されています。

## 目的・背景

- READMEは、演算を外部の計算機、算術ルックアップテーブル、記号処理器に委ねず、ニューラルネットワーク内で行う自己完結型モデルとしてP5を紹介しています。

## 依存関係

- READMEの実行案内ではPython 3.12とPyTorchを使用します。参照実行に使ったPyTorchの版は2.5.1と記載されています。

## 実行条件

- CPUまたはNVIDIA GPUで実行する手順があります。GPU利用ではCUDA環境に応じたPyTorchをインストールし、CLIの`--device cuda`を指定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone https://github.com/theodorDiaconu/tiny-arithmetic-transformer.git`、`cd tiny-arithmetic-transformer`、CPUの場合は`python -m pip install torch --index-url https://download.pytorch.org/whl/cpu`を実行し、例として`python solve.py "111111111^2=" "1/7="`を実行します。

## 変更履歴

- 2026-12-27: 初回登録
