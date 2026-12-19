---
name: "EDGE (Editable Dance Generation From Music)"
genre: "3d-motion"
url: "https://github.com/Stanford-TML/EDGE"
repo: "Stanford-TML/EDGE"
license: "MIT"
stars: 593
language: "Python"
created: "2023-03-28"
updated: "2024-01-05"
forks: 103
open_issues: 40
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 5191
archived: false
flags: ["unverified"]
risk_notes: "X投稿が述べる「独自の3Dエディターへの統合」「ビートに合わせたカット」「動きに応じたカメラ制御」は、確認したREADMEでは裏付けられません。投稿者の説明として扱い、このリポジトリの機能としては記載しません。実用上の動作と再現性は未確認です。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/thegreatest_sv/status/2121991111648399669"]
fetched_at: "2026-12-19T12:24:04.871541+00:00"
---

# EDGE (Editable Dance Generation From Music)

## 出来ること

- 音楽に合わせたダンスモーションを生成する研究用PyTorch実装です。生成モーションはFBXに変換し、Blenderに読み込んで別のリグへリターゲットできます。

## 目的・背景

- EDGEは音楽への忠実さと編集可能性を備えたダンス生成を目指す研究実装です。READMEはCVPR 2023の論文を紹介し、物理的妥当性、ビート整合性、多様性の評価とユーザー調査について著者らの報告を記載しています。

## 依存関係

- READMEに記載された主な依存ライブラリはjukemirlib、pytorch3d、accelerateです。Blenderへのインポート用にはwineが任意で必要です。

## 実行条件

- 64ビットPython 3.7以降、PyTorch 1.12.1、GPUあたり16 GB以上のRAMを要求しています。Linuxを推奨し、Windowsは公式サポート対象外です。READMEの検証例はDebian 10、Python 3.7.12、16 GB RAM、NVIDIA T4 1基、CUDA 11.6です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- チェックポイントをGoogle Driveから取得するか`bash download_model.sh`を実行し、`demo.ipynb`で基本操作を確認します。独自の音楽は`.wav`ファイルをディレクトリに置き、`python test.py --music_dir custom_music/`で処理します。生成モーションをFBXにするには、保存した`.pkl`を入力ディレクトリに移して`python SMPL-to-FBX/Convert.py --input_dir SMPL-to-FBX/smpl_samples/ --output_dir SMPL-to-FBX/fbx_out`を実行します。READMEはファイル名に空白や括弧を含めると予測できない挙動が起こりうるとしています。

## 変更履歴

- 2026-12-19: 初回登録
