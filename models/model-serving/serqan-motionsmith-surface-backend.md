---
name: "MotionSmith Surface — Windows Backend"
genre: "model-serving"
url: "https://huggingface.co/Serqan/MotionSmith-Surface-Backend"
model: "Serqan/MotionSmith-Surface-Backend"
license: "other"
flags: ["unverified"]
risk_notes: "作者のREADMEに記載された機能・手順・環境条件を確認。独立した実機検証はしていない。各モデル重みは別配布で、提供元ごとの利用条件が適用される。Chordのコードと重みにはResearch-Only条件があり、商用利用は禁止とREADMEに記載。"
downloads: 0
likes: 0
created: "2026-10-19"
updated: "2026-10-27"
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/cutetoxicguy/status/2137632177181638734"]
fetched_at: "2027-01-01T20:59:35Z"
---

# MotionSmith Surface — Windows Backend

## 出来ること

- 作者のREADMEによると、MotionSmith SurfaceはBlenderで使うメッシュテクスチャ生成と画像からのPBRマテリアル推定を提供する。Textureワークフローはテキストや参照画像から複数視点を生成し、UVテクスチャをベイクしてマテリアルを割り当てる。PBR Materialワークフローは1枚の画像からBase Color、Normal、Roughness、Metallic、Heightを推定する。Heightは自動でディスプレイスメントへ接続されない。

## 目的・背景

- Blender内でローカルComfyUIバックエンドを使い、メッシュのテクスチャ作成と画像ベースのPBR素材作成を行うための配布物。これは推論APIやモデルチェックポイントではなく、モデル重みを含まないWindowsランタイムとREADMEが説明している。

## 収録ファイル

- README記載の配布物はBlenderアドオンZIP、単体セットアップ用BAT、モデル重みを含まないWindowsバックエンドZIP。バックエンドにはComfyUI 0.27.0、Python 3.12.10、PyTorch 2.8.0 + CUDA 12.8、UltraTex関連ノード、Chord、GGUF、comfy-mtb等が含まれる。モデル重みは別途取得する。

## 実行条件

- 作者のREADME記載: 64-bit Windows、Blender 5.0以降（5.2でテスト）、互換性のあるNVIDIA CUDA GPU。VRAM使用量はモデル、ワークフロー、解像度に依存する。バックエンドZIPは約4.43 GB、バックエンドやモデルがない状態での全ダウンロードは約21.5 GiB、初回セットアップには35 GiB以上の空き容量を推奨。各コンポーネントとモデル重みにはそれぞれのライセンス・利用条件がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEの手順: BlenderのPreferences → Add-ons → Install from DiskでアドオンZIPを導入し、有効化してPreferencesのInstallを実行する。セットアップはローカルディスク上のComfyUIや共有モデルフォルダを検索し、候補の重みをサイズとSHA-256で検証する。互換バックエンドがあれば再利用し、なければSurface用バックエンドを導入する。セットアップ画面に表示されるComfyUI DirectoryとPython ExecutableをBackend preferencesに設定して保存し、3D ViewのN → Surfaceからサーバーを起動する。Chordは利用条件への同意やHugging Faceログイン、Read tokenが必要な場合があり、Textureのセットアップを続けるためスキップ可能。

## 変更履歴

- 2027-01-01: 初回登録
