---
name: "VLX-Seek"
genre: "model-serving"
url: "https://github.com/om-ai-lab/VLX-Seek"
repo: "om-ai-lab/VLX-Seek"
license: "unknown"
stars: 2332
language: "Python"
created: "2026-06-26"
updated: "2026-11-14"
forks: 346
open_issues: 3
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 21
size_kb: 26311
archived: false
flags: ["unverified"]
risk_notes: "README says the checkpoint is hosted on Hugging Face and first-run inference downloads weights, but checkpoint access conditions and license are not established in the supplied README. Repository license is reported as unknown by the supplied GitHub metadata. GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/xiangxiang103/status/2119610927490519195"]
fetched_at: "2026-11-22T16:13:15.086834+00:00"
---

# VLX-Seek

> 出典の確認日時: 2026-11-22 16:12 UTC ～ 2026-11-22 16:13 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 画像とテキストクエリから対象領域を検索・参照し、位置特定、物体インスタンスの区別、複数対象の推論、該当対象がない場合の拒否を行うことを目指す細粒度視覚認識VLM。座標列を直接生成する代わりに、候補領域を領域トークンとして扱い、対応領域を選択する方式を説明している。README記載の性能向上や誤検出抑制は作者の説明であり、独立実測値ではない。

## 目的・背景

- エッジ側の具現化視覚タスクで、画像中の物体を理解するだけでなく、どこにあるか、記述に該当する個体はどれか、対象が存在しないかを扱う目的。座標生成の形式上の脆さや出力長を課題として挙げ、領域検索・参照へ置き換える設計を示している。

## 依存関係

- README記載の要件はPython 3.10以上とPyTorch。実行環境に合わせたPyTorchビルドが必要。依存パッケージの詳細はリポジトリのrequirementsファイルを参照。

## 実行条件

- READMEではLinux（CUDA/NPU）およびmacOS（Apple Silicon MPS）での推論テストを記載。NVIDIA CUDA GPU、Ascend NPU、またはApple Silicon MPSを推奨。Apple SiliconではMPSを利用するためmacOSホスト上で直接実行し、DockerからはホストのMPSドライバを利用できないと説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、`pip install -r requirements.txt`を実行。Hugging Faceからモデルを読み込む例は、`python inference.py --model-path omlab/VLX-Seek-1.5-10B --image-path demo/demo_image.jpg --task detection --text "orange; apple"`。初回実行時にモデル重みをダウンロード・キャッシュする。Apple Siliconでは`pip install -r requirements_mac.txt`と`--device mps`または`VLX_SEEK_BACKEND=apple`を使用する。

## 変更履歴

- 2026-12-05: 初回登録
