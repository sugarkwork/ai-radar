---
name: "Physika と Blender 標準の剛体を7場面で比較"
genre: "article"
url: "https://vfx-desk.com/articles/yt-wicwpptowkm"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "速度・崩れ方の数値は記事投稿者による計測で、独立実測ではない。比較対象はPhysika 0.2.1であり、記事は0.3.0で同じ7場面を再計測した結果を確認していない。Physika公式READMEではBlender 4.5以上が対応条件として示されている。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/VFXDESK/status/2136339838412771695"]
fetched_at: "2026-12-25T12:16:47.056123+00:00"
---

# Physika と Blender 標準の剛体を7場面で比較

## テーマ

- Blender用物理エンジンPhysikaとBlender標準の剛体計算を、同じ7場面で比較した記事。大量の剛体を含む破壊・崩壊ショットの計算時間や、衝突前に破片が崩れるなどの差を扱う。

## 著者の主張

- 記事内の投稿者計測では、36,352枚のドミノの計算時間はPhysikaが12.28秒、Blender標準が475.2秒。7場面すべてでPhysikaの計算時間が短かったと報告している。建物の例では、鉄球が当たる前に1m以上下がった破片はPhysika 0個、標準7,208個。記事には `uvx physika install-blender` で導入し、`uvx physika doctor --json` で状態を確認する手順もある。

## 裏取り・注意点

- 記事によれば計測はWindows 11、Core Ultra 9 285K、メモリ64GB、Blender 5.2.1の1台で行い、各条件を交互に3回実行して中央値を採用。投稿者自身が、Blender標準側の設定を最適化した比較ではないことや、どちらが物理的に正しいかの結論は出していないことを説明している。公式READMEにはBlender 4.5以上の対応条件と導入・点検コマンドが記載されている。導入や再計測は未実施。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://vfx-desk.com/articles/yt-wicwpptowkm
Physika公式README: https://github.com/voyager-so/physika/blob/main/README.md

## 変更履歴

- 2026-12-25: 初回登録
