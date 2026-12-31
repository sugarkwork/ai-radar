---
name: "UE5 VFXブレイクダウン用ツールの作り方"
genre: "article"
url: "https://vfx-desk.com/articles/yt-xtvu3mafrg4"
published: "2026-12-21"
flags: []
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/VFXDESK/status/2138094232359575729"]
fetched_at: "2026-12-31T08:40:10.216936+00:00"
---

# UE5 VFXブレイクダウン用ツールの作り方

## テーマ

- 完成した背景のアセットを空中から順に元の位置へ降ろし、組み上がる様子をブレイクダウン映像にするUnreal Engineのブループリントツール。

## 著者の主張

- 記事では、矢印の向きに沿った距離を内積で求め、距離を0〜1に正規化して元位置と持ち上げ位置の間を補間する流れを紹介。元位置を記録し、対象アクターの収集と除外リスト、オン・オフ切替を加え、Sequencerで動かしてMovie Render Queueから書き出す。書き出し時に動かない場合のConstruction ScriptやEvent Tickの扱いも説明している。

## 裏取り・注意点

- Epic Games Communityの作者チュートリアルで、既存アクターを使う段階的な手順、Blueprintの基礎知識が前提であること、Unreal Engine 5.8.4が対象であることを確認。記事内の手順・性能値は解説記事および作者の説明として扱い、こちらでの実機再現や性能測定はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- VFX DESK「UE5 VFX ブレイクダウン用ツールの作り方」およびEpic Games Community「Building a Cinematic VFX Breakdown Tool with Blueprints in Unreal Engine 5.8」。

## 変更履歴

- 2026-12-31: 初回登録
