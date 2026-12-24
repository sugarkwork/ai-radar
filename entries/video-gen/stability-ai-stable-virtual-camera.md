---
name: "Stable Virtual Camera (SEVA)"
genre: "video-gen"
url: "https://github.com/Stability-AI/stable-virtual-camera"
repo: "Stability-AI/stable-virtual-camera"
license: "unknown"
stars: 1695
language: "Python"
created: "2025-02-19"
updated: "2026-03-03"
forks: 132
open_issues: 25
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 57753
archived: false
flags: ["unverified"]
risk_notes: "READMEは出力にも非商用ライセンスが適用されると案内していますが、ライセンスの名称や具体的な条件はREADMEから確定できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2133849759232500049"]
fetched_at: "2026-12-24T07:21:27.047773+00:00"
---

# Stable Virtual Camera (SEVA)

## 出来ること

- Stable Virtual Camera (SEVA) は、任意の数の入力ビューと目標カメラ位置をもとに、シーンの3D整合性を保った新規視点を生成する拡散モデルです。GradioデモはGUIで利用でき、CLIデモでは入力ビューや目標カメラ位置などを細かく指定できます。これらはREADMEに記載された機能説明で、ここでは独立した実機検証を行っていません。

## 目的・背景

- Novel View Synthesis（新規視点合成）を行う汎用モデルとして紹介されています。READMEにはモデル版1.0と1.1が掲載され、1.1は1.0で既知だった前景オブジェクトが背景から分離する場合の問題を修正したと記載されています。

## 依存関係

- READMEに記載された最低条件はPython 3.10以上、PyTorch 2.6.0以上です。デモ利用や開発には追加依存関係があり、詳細はリポジトリのdocs/INSTALL.mdを参照するよう案内されています。

## 実行条件

- モデル重みの取得にはHugging Faceへの認証とモデルカードでのアクセス申請が必要です。Windowsではflash attentionがネイティブ環境で未対応として、WSLの利用が案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、リポジトリを再帰的にcloneし、`pip install -e .`でインストールします。Hugging Faceに`huggingface-cli login`で認証してモデルカードからアクセスを申請した後、GUIは`python demo_gr.py`、CLIは`python demo.py --data_path <data_path> [additional arguments]`で起動します。

## 変更履歴

- 2026-12-24: 初回登録
