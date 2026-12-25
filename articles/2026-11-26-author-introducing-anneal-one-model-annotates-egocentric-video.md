---
name: "Introducing Anneal: one model annotates egocentric video"
genre: "3d-motion"
url: "https://dex-gem.ai/blog/introducing-anneal/"
published: "2026-11-26"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2133396785687343459"]
fetched_at: "2026-12-25T08:53:31.868258+00:00"
---

# Introducing Anneal: one model annotates egocentric video

## テーマ

- 一人称動画から両手の3D姿勢、実寸スケールのカメラ軌跡、時刻付きの動作説明を生成する Anneal の研究手法。カメラ座標と世界座標の手姿勢を出力し、動画内の動作と対応付ける。

## 著者の主張

- 凍結した Cosmos 3 を共通基盤とし、姿勢側では LoRA と逆ダイナミクスのヘッドを利用する。言語側は英語のサブタスクを開始・終了時刻付きで生成する。姿勢側は16秒の窓を双方向に参照し、短い遮蔽中の手も推定すると説明する。著者の HOT3D 評価では、全可視手を誤検出なしで対応付けたフレームは99.2%。サービスの16秒クリップ処理時間は中央値6.7秒と報告する。

## 裏取り・注意点

- 構成、評価指標、比較表は著者の記事で確認。99.2%は姿勢の位置精度ではなくフレーム単位の対応付け指標。比較表の一部手法の数値は各論文からの引用。処理時間は著者のサービス測定値で、利用環境による再現性は未確認。世界座標の誤差はカメラ軌跡の誤差に影響され、HOT3D では追加のバンドル調整の有無で結果が異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- DexGEM Lab、2026-11-26 公開。「Introducing Anneal: one model annotates egocentric video」https://dex-gem.ai/blog/introducing-anneal/

## 変更履歴

- 2026-12-25: 初回登録
