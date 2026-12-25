---
name: "Pixel Art Fixer"
genre: "image-gen"
url: "https://github.com/Retro-Diffusion/pixel-art-fixer"
flags: ["unverified"]
risk_notes: "元投稿の抜粋は建築映像の照明・遮蔽・法線処理を説明しており、添付READMEの機能とは一致しない。掲載内容は対象リポジトリのREADMEに基づく。精度・速度は作者の報告で、独立検証は未実施。"
repo: "Retro-Diffusion/pixel-art-fixer"
stars: 745
forks: 64
open_issues: 3
size_kb: 8811
language: "Python"
created: "2026-07-13"
updated: "2026-07-15"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/BeyondTheBoxCN/status/2136100598919369176"]
fetched_at: "2026-12-25T00:53:48.734184+00:00"
---

# Pixel Art Fixer

## 出来ること

- 画像から疑似ピクセルの格子を検出し、各セルを1画素に再構成する。CLIで検出結果のJSON、再構成画像、格子の重ね合わせ画像を出力できる。フォルダー単位の処理とPython APIも提供する。

## 目的・背景

- 生成画像や拡大・圧縮処理で生じた格子のずれ、非整数倍率、輪郭のぼけなどを扱う。複数の検出手法の合意と評価指標で格子を推定し、領域の決定と原画像からの色取得を分けて再構成する。画像処理にモデルは不要。著者はベンチマークで完全な元解像度の復元率77%、格子位置の一致率94%と報告している。損傷が大きい画像には純粋な画像処理の限界があると説明している。

## 依存関係

- Python版はnumpy、scipy、opencv-python、Pillowを使用する。Rust版は安定版Rustツールチェーンとcargoが必要で、READMEではシステムライブラリやOpenCVは不要とされる。

## 実行条件

- Python 3.9以上。Rust版は安定版Rustツールチェーンを使用する。READMEにOSの対応範囲の明記はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python版は `cd python`、`pip install -r requirements.txt` の後、`python -m pixelfixer.cli input.png --extract out.png` を実行する。検出のみなら `python -m pixelfixer.cli input.png`、格子表示は `--overlay grid.png` を使う。Rust版は `cd rust`、`cargo build --release` でビルドする。

## 変更履歴

- 2026-12-25: 初回登録
