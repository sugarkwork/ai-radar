---
name: "Padel Match Analytics Using YOLO Segmentation, Pose Estimation, Court Homography & 3D Ball Tracking"
genre: "article"
url: "https://www.linkedin.com/pulse/padel-match-analytics-using-yolo-segmentation-pose-court-arshad-iamnf/"
published: "2026-12-07"
flags: ["unverified"]
risk_notes: "手法と生成結果は著者の説明に基づく。独立した性能検証や実用・再現性は未確認。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/tokufxug/status/2130493011931103456"]
fetched_at: "2026-12-28T20:45:30.859133+00:00"
---

# Padel Match Analytics Using YOLO Segmentation, Pose Estimation, Court Homography & 3D Ball Tracking

## テーマ

- 固定カメラで撮影したパデルの試合映像を解析し、選手・ボールの追跡、ショット分類、ラリー単位の情報を作るコンピュータビジョンの構成例。

## 著者の主張

- Qazi Ammar Arshadは、YOLO11とByteTrackで4人の選手を追跡し、コート境界で隣接コートの選手を除外、速度・移動距離・コートカバー範囲を算出すると説明。ボール検出にはYOLOと色ベースの動き検出を使い、軌跡と検出抜けを処理する。ホモグラフィでコートを較正し、カメラパラメータからボールの位置・高さ・バウンドを推定する。ボールの方向変化とポーズ推定で打球を検出し、ショット種別とラリーを分類すると述べている。

## 裏取り・注意点

- 記事本文に処理段階と手法の説明があるため、手順の一次出典として採用。性能値や独立した動作検証は記事中で確認できず、記載された効果・結果は著者の報告として扱う。実用性と再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Qazi Ammar Arshad, “Padel Match Analytics Using YOLO Segmentation, Pose Estimation, Court Homography & 3D Ball Tracking” — https://www.linkedin.com/pulse/padel-match-analytics-using-yolo-segmentation-pose-court-arshad-iamnf/

## 変更履歴

- 2026-12-28: 初回登録
