---
name: "Walk These Ways: Go1 Sim-to-Real Locomotion Starter Kit"
genre: "other"
url: "https://github.com/Improbable-AI/walk-these-ways"
repo: "Improbable-AI/walk-these-ways"
license: "unknown"
stars: 1480
language: "Python"
created: "2022-11-15"
updated: "2024-06-16"
forks: 225
open_issues: 9
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 81605
archived: false
flags: ["unverified"]
risk_notes: "APIの測定値ではlicenseがunknown。READMEは再配布コードが元のライセンスを保持すると述べていますが、この入力ではライセンス本文を確認できず、利用条件は未確定です。READMEの実機展開手順は「Place the robot」で途切れており、続きは確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134592142853231055"]
fetched_at: "2026-12-21T03:15:18.528433+00:00"
---

# Walk These Ways: Go1 Sim-to-Real Locomotion Starter Kit

## 出来ること

- READMEによると、Go1向けにPPO、Isaac Gym、ドメインランダム化、Multiplicity of Behavior（MoB）を使った強化学習ポリシーを学習でき、学習済みMoBポリシーをシミュレーションで評価し、`unitree_legged_sdk`を使ってGo1へ展開できます。これはREADMEに記載された機能で、独立した実機検証の結果ではありません。

## 目的・背景

- 「Walk these Ways: Tuning Robot Control for Generalization with Multiplicity of Behavior」（CoRL 2022）の実装として紹介されています。環境はlegged_gymとIsaac Gymを基にし、学習コードはrsl_rlを基にするとREADMEに記載されています。

## 依存関係

- README記載の学習環境構築手順では、PyTorch 1.10.0+cu113一式、Isaac Gym Preview 4、リポジトリ内の`go1_gym`パッケージを使います。実機展開には`unitree_legged_sdk`を使うとあります。

## 実行条件

- シミュレーション学習・評価にはNVIDIA GPUが必要とREADMEにあります。既定設定の推奨VRAMは少なくとも10GB、学習時の説明では約12GBです。環境数を減らせばより小さいGPUでも実行できるが、学習は遅くなると記載されています。実機展開コードの対象はUnitree Go1 Eduで、Edu版が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの学習手順は、PyTorch 1.10.0+cu113をインストールし、Isaac Gym Preview 4を導入して`isaacgym/python`で`pip install -e .`を実行、続いてリポジトリで`pip install -e .`を実行します。環境確認は`python scripts/test.py`、学習は`python scripts/train.py`、学習済みポリシーのシミュレーション評価は`python scripts/play.py`です。記載された手順の実行結果は独立確認していません。

## 変更履歴

- 2026-12-21: 初回登録
