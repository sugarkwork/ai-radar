---
name: "VoxRivet"
genre: "3d-motion"
url: "https://github.com/khalil1250/VoxRivet"
repo: "khalil1250/VoxRivet"
license: "MIT"
stars: 15
language: "Python"
created: "2026-12-29"
updated: "2026-12-29"
forks: 0
open_issues: 0
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 15
size_kb: 10754
archived: false
flags: ["unverified"]
risk_notes: "作者による視覚ベンチマークの結果であり、独立した再現確認は未実施。READMEではWindows上のRTX 5080・16 GB VRAM・ComfyUI 0.46.2でローカル生成をテスト済みと記載。LinuxのGPU実行は未検証、macOS Apple Siliconは実験的で、条件によってエクスポートできない場合がある。モデル重みと第三者ソフトウェアには各自のライセンスが適用される。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/mapte_fireball/status/2138159363982307389"]
fetched_at: "2026-12-30T14:59:39.373742+00:00"
---

# VoxRivet

## 出来ること

- ComfyUIのTRELLIS.2およびPixal3Dを利用し、参照画像からテクスチャ付きGLBを生成する。バッチ単位で処理し、オブジェクトごとの三角形数目標、処理再開、メッシュ検査、リメッシュに対応。Z-Image-Turboを使う参照画像生成のワークフローもREADMEに案内がある。READMEの比較では、20オブジェクトに対するSolid 512設定がwatertight mesh 17/20、non-manifold edge合計6、silhouette IoU中央値98.47%。これはREADMEに記載された比較結果。

## 目的・背景

- 生成した3DモデルをGLBとして出力し、インポート前にメッシュを確認・整形することを目的とする。READMEはComfyUI標準のRemeshMeshノードによるリメッシュ比較を掲載している。

## 依存関係

- ローカル生成にはComfyUIと、TRELLIS.2およびRemeshMeshのネイティブノードが必要。AssetGenはComfyUIのPython環境を使って推論する。初回の重み取得ではHugging Faceから最大8.4 GiBをcurlで取得するとREADMEに記載。モデル重みと第三者ソフトウェアには個別のライセンスがある。

## 実行条件

- README記載のローカル生成テスト環境はWindows、RTX 5080・16 GB VRAM、ComfyUI 0.46.2。LinuxはNVIDIA CUDA推奨でGPU実行は未検証。macOS Apple Siliconは実験的で、MPS制限によりエクスポートできない場合がある。サンプルGLBの情報表示・プレビュー・寸法調整はWindows、Linux、macOSでCPU実行でき、ComfyUIやモデル重みは不要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- uvと既存のComfyUI環境を用意し、リポジトリのQuick startに従って `uv sync --locked --python 3.12` を実行。重みを確認・取得するには `uv run assetgen download`、参照画像から生成するには例として `uv run assetgen model --jobs bunny=examples/bunny.png --out outputs --preset game-ready --remesh 512 --uv-padding 1 --seed 643911 --resume` を実行する。生成物は `outputs/bunny/bunny.glb`。READMEのベンチマーク設定 `--uv-padding 1` は遠距離でテクスチャ滲みの警告を出すため、通常利用では省略して4ピクセルのプリセット余白を使うようREADMEが案内している。

## 変更履歴

- 2026-12-30: 初回登録
