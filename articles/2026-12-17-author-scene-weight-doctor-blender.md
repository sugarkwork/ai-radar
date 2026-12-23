---
name: "Scene Weight Doctor の Blender シーン診断手順"
genre: "article"
url: "https://vfx-desk.com/articles/scene-weight-doctor"
published: "2026-12-17"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/VFXDESK/status/2135170225457033373"]
fetched_at: "2026-12-23T22:34:10.987939+00:00"
---

# Scene Weight Doctor の Blender シーン診断手順

## テーマ

- Blender のシーンが重い原因を調べる手順。Scene Weight Doctor を導入後、サイドバーの Scene Weight タブを開き、Audit を押す。結果の件数と FIX FIRST を確認し、対象オブジェクトのインスタンス数や元メッシュの密度を見直す。

## 著者の主張

- 記事は配布元の説明に基づき、評価後の三角形数、インスタンスの増加分、サブディビジョン設定の差、非表示オブジェクト、パーティクル、テクスチャメモリを報告すると紹介している。掲載例では ScatterRock 1,000 個が 320,000 三角形となり、FIX FIRST に選ばれたとする。配布元は Blender 2.80 以降、追加依存なしと説明している。

## 裏取り・注意点

- 配布元ページで Audit の操作、診断項目、対応 Blender 版、GPL-3.0-or-later を確認。配布元は試験シーンでの検算と単体テスト 15/15 を報告している。実用性・再現性は独立には未確認（unverified）。レンダー時の負荷やテクスチャメモリは推定値を含む。フレームレートは算出せず、シーンも自動変更しない。記事にある価格は 12 月 22 日時点の記録で、配布ページの表示は通常 12 USD、セール 9.60 USD。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事 https://vfx-desk.com/articles/scene-weight-doctor （2026-12-17 公開）
作者の配布ページ https://critandpixel.itch.io/scene-weight-doctor （critandpixel）

## 変更履歴

- 2026-12-23: 初回登録
