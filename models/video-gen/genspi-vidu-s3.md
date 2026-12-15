---
name: "Vidu S3"
genre: "video-gen"
url: "https://huggingface.co/GensPI/Vidu-S3"
model: "GensPI/Vidu-S3"
license: "other"
downloads: 0
likes: 714
created: "2026-12-02"
updated: "2026-12-10"
flags: ["unverified"]
risk_notes: "重みの利用には、READMEによるとアクセス権のあるHugging Faceアカウントでログインし、T5Gemmaの利用条件に同意する必要がある。ライセンスでは米国・EU・英国・韓国が許諾対象地域から除外され、年収入が100万米ドルを超える場合などに書面許諾が必要となる。実際の利用条件はライセンス本文を確認すること。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/iecbearli/status/2130125007057801612"]
fetched_at: "2026-12-15T07:34:16Z"
---

# Vidu S3

## 出来ること

- 公式READMEでは、Vidu S3-Avatarはポートレートを口の動きや身体動作と同期させ、音声やテキストでキャラクターを操作するモデル、Vidu S3-Editingはカメラ映像や録画動画をテキスト指示や参照画像で編集するモデルと説明されている。両系統にProとMiniのバックボーン、タスク別refinerがある。リアルタイム1080p対応もREADMEの説明であり、ここで独立に性能を検証したものではない。

## 目的・背景

- リアルタイムのキャラクター対話と動画編集を行うモデル群。公式READMEはAvatarとEditingの推論コード、Directorサービス、ブラウザークライアント、設定例、サンプル入力を含むと説明している。投稿者は、開発者がAPI利用と自前デプロイを選べることなどを評価しているが、コスト低減や事業機会の効果は投稿者の見解で、独立確認していない。

## 収録ファイル

- 公式READMEによると、リポジトリには推論コード、S3-Director、S3-Studio、設定例、AvatarおよびEditingのサンプル入力が含まれる。モデルチェックポイントは実行時に別途取得する。指定されたHugging Faceページにはモデルファイル群とCommunity Model License Agreement、NOTICEがある。

## 実行条件

- 公式README記載の条件はLinux GPUサーバー、Python 3.14。バンドル設定のStudioはNVIDIA GPU 8基（各32GB以上のVRAM推奨）、選択モデルに応じ初回キャッシュ用70～150GB、DashScope APIキー、WebCodecs H.264対応ブラウザーが必要。CLIはNVIDIA GPU 4基と記載。重み取得にはアクセス権のあるHugging FaceアカウントとT5Gemmaの条件への同意が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 以下は公式READMEの手順。Linux GPUサーバーでPython 3.14環境を作成し、公式リポジトリをcloneして依存関係を導入する。重みへのアクセス権とT5Gemmaの条件への同意を済ませ、Hugging Faceにログインする。Studioを起動する場合はDashScope APIキーを入力して `bash scripts/start-all.sh --local` を実行し、ブラウザーで `http://localhost:8000` を開く。READMEはAvatarで画像を初期フレームとして指定し、音声またはテキストで指示する操作、Editingでカメラまたは動画を選び、テキスト指示や最大2枚の参照画像を指定する操作を説明している。手順の実用性・再現性は独立確認していない。

## 変更履歴

- 2026-12-15: 初回登録
