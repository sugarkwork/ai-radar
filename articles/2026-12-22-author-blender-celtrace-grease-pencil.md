---
name: "Blenderアドオン CelTrace：動画をGrease Pencilの線画キーフレームに変換する手順"
genre: "article"
url: "https://vfx-desk.com/articles/celtrace"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "手順と機能説明は記事および作者の配布ページに基づく。アドオンの実機動作や再現性は独立確認されていない。作者のWindows環境での確認報告は独立実測ではない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/VFXDESK/status/2138679590256332812"]
fetched_at: "2027-01-01T08:18:42.556888+00:00"
---

# Blenderアドオン CelTrace：動画をGrease Pencilの線画キーフレームに変換する手順

## テーマ

- BlenderアドオンCelTraceを使い、動画の既存フレームをGrease Pencilの線画キーフレームとして取り込む手順と、取り込み後に編集できる内容を紹介する記事。

## 著者の主張

- 記事によると、アドオンZIPを展開せずにBlenderのInstall from Diskで導入し、シーンのフレームレートを動画に合わせる。Object Modeの3D ViewportでNキーからCelTraceのChoose Videoを開き、動画、範囲、取り込み間隔、描画方式を設定する。Preview First Frameで確認してからImport as Animationを実行する。記事は、線の形や位置の編集、Dope Sheetで次のキーを移動して絵を長く止める方法、線と塗りを別レイヤーにする方式も説明している。

## 裏取り・注意点

- Superhiveの作者配布ページにも、拡張ZIPをInstall from Diskで導入し、Object ModeのNパネルから動画を選んでImport as Animationを実行する手順が掲載されている。配布ページはBlender 4.5以降とし、作者はWindows上のBlender 4.5.3および5.3.0で試したと記載している。写真、グラデーション、モーションブラー、強い圧縮などでは手直しが必要になりやすく、ポーズ選択や中割り生成は行わないと作者は説明している。実機動作と再現性は独立確認されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・公開日: https://vfx-desk.com/articles/celtrace
作者の配布ページ・手順・互換性の説明: https://superhivemarket.com/products/celtrace

## 変更履歴

- 2027-01-01: 初回登録
