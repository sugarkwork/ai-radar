---
name: "FoundationFlow"
genre: "3d-motion"
url: "https://github.com/nvidia-isaac/FoundationFlow"
flags: ["unverified"]
risk_notes: "非商用研究用途限定。重みの取得にはアクセス申請が必要。DINOv3と第三者コードには別ライセンスが適用される。 GitHub APIでライセンスを確認できていません。"
repo: "nvidia-isaac/FoundationFlow"
stars: 15
forks: 0
open_issues: 0
size_kb: 26040
language: "Python"
created: "2026-11-23"
updated: "2026-12-22"
archived: false
license: "unknown"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/tokufxug/status/2135558413769986206"]
fetched_at: "2026-12-23T10:31:10.982334+00:00"
---

# FoundationFlow

## 出来ること

- 2枚のRGB-D画像から画素ごとの2Dフロー、逆深度変化、メートル単位の3Dフローを推定する。Python APIとデモを提供する。

## 目的・背景

- 作者によれば、合成データのみで学習したモデルを運転、人体動作、ロボット操作などにゼロショット適用する。リポジトリは推論と評価を提供する。

## 依存関係

- PyTorch 2.4以上とCUDA。任意のCUDA相関カーネルのビルドにはPyTorchと対応するCUDA toolkit、setuptools、ninjaが必要。未ビルド時はPyTorch実装にフォールバックする。

## 実行条件

- Conda環境または手動インストールを使用。モデル重みはHugging Faceから取得する。独自入力にはRGB画像2枚、深度画像2枚、共有の3×3内部行列が必要。深度は16-bit PNGのmmまたはnpyのm。深度スケールの誤設定はエラーなしで結果を劣化させるとREADMEは説明する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従い `git clone https://github.com/nvidia-isaac/FoundationFlow.git`、`cd FoundationFlow`、`conda env create -f environment.yml`、`conda activate foundationflow` を実行。モデルページでアクセス申請後、`pip install -U huggingface_hub`、`hf auth login`、`hf download nvidia/FoundationFlow foundationflow_v1.pth --local-dir checkpoints/foundationflow`。`python scripts/run_demo.py --out_dir outputs/demo` で scene_flow.npz と visualization.png を生成する手順が示されている。

## 変更履歴

- 2026-12-23: 初回登録
