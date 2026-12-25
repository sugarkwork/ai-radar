---
name: "Maya GeoTracker Mesh Warp 面トラッキング"
genre: "article"
url: "https://vfx-desk.com/articles/yt-bx4myshnp00"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "手順は記事と作者の説明に基づく。記事執筆者によるMaya上での動作確認や追跡精度の独立実測は確認できず、実用性・再現性は未確認。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/VFXDESK/status/2136344301370253406"]
fetched_at: "2026-12-25T12:15:09.661787+00:00"
---

# Maya GeoTracker Mesh Warp 面トラッキング

## テーマ

- Maya GeoTracker v1.3.3に追加されたMesh Warpで、メッシュ上の範囲を指定して実写映像に沿う変形を追跡し、修正して書き出す手順を紹介する記事。

## 著者の主張

- 記事では、動かす範囲をブラシで塗り、基準フレームと硬さを選んでTrack Mesh Warpを実行し、MayaのGrab・Smooth・Relaxブラシでずれを直してキーを打つ流れを説明している。修正をショット全体になじませ、結果をブレンドシェイプに焼き込み、Alembic（.abc）で出力できるとしている。記事内の動画作例には複数の手動修正キーがある。

## 裏取り・注意点

- 記事は具体的な操作手順と作例上の修正状況を記載しており、ナレッジ記事として採用する。公式GitHub READMEはMaya 2022〜2026向けのGeoTrackerであることを説明しているが、記事のMesh Warp操作を独立に実機検証した証拠ではない。実用性、追跡精度、再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・公開日: https://vfx-desk.com/articles/yt-bx4myshnp00
公式リポジトリREADME: https://github.com/StormvnCGi/maya-geotracker

## 変更履歴

- 2026-12-25: 初回登録
