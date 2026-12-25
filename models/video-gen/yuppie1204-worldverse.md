---
name: "WorldVerse"
genre: "video-gen"
url: "https://huggingface.co/Yuppie1204/WorldVerse"
model: "Yuppie1204/WorldVerse"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "配布ページとREADMEはWeb取得不可。ライセンスは取得済みメタデータに基づく。推論コードの公開状況は確認できない。"
downloads: 0
likes: 0
created: "2026-12-24"
updated: "2026-12-24"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Machinedelusion/status/2136267431337136325"]
fetched_at: "2026-12-25T04:49:00+00:00"
---

# WorldVerse

## 出来ること

- 著者論文によると、単一画像や複数の参照画像から、指定したカメラ位置・姿勢に対応する新規視点画像や連続軌道の映像を生成する。点群や3D Gaussian Splatting（3DGS）によるガイドにも対応する。対象は静的シーンで、物体の動きや物理的相互作用は扱わない。

## 目的・背景

- Wan2.1-I2V-14Bを基盤に、フレーム単位の潜在表現、双方向の共同Attention、カメラ姿勢の順位を使うRankRoPEを導入する。著者は、離散視点と連続軌道を組み合わせ、再訪時の見え方の一貫性を維持する手法として説明している。

## 収録ファイル

- 配布先はHugging FaceのYuppie1204/WorldVerse。取得済みメタデータではApache-2.0。ファイル一覧は取得できず、個別の重みファイル名やWorldVerse-ARの同梱は確認できない。

## 実行条件

- 論文ではWorldVerseのデノイザーを17.24Bパラメータと報告。WorldVerse-ARの速度測定はNVIDIA H20を使用し、832×480の80フレームを生成した条件で行われた。必要VRAM、OS、依存パッケージの確定要件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 論文では参照画像と目標カメラ姿勢を入力し、必要に応じて3D再構成から得た点群や3DGSのレンダリングを与える。カメラ条件のみでの生成も記述されている。公開推論コードの手順は確認できないため、具体的な実行コマンドは記載しない。

## 変更履歴

- 2026-12-25: 初回登録
