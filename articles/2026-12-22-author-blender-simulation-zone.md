---
name: "Blender の Simulation Zone の仕組みと使い方"
genre: "article"
url: "https://vfx-desk.com/articles/yt-pdkgx-gnvze"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "記事によると手順の再現確認は未実施。使用Blender版も本文では特定されていない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/VFXDESK/status/2138768425224917271"]
fetched_at: "2027-01-01T07:44:19.492730+00:00"
---

# Blender の Simulation Zone の仕組みと使い方

## テーマ

- BlenderのGeometry NodesにあるSimulation Zoneの基本的な考え方と、回転・積み上げ・パーティクルを組む手順を紹介する記事。

## 著者の主張

- 記事では、Simulation Zone内のノードは毎フレーム評価されるため、ゾーン内にTransform Geometryを置くと回転が続き、Join Geometryを使うと形状をフレームごとに追加できると説明している。らせん階段の例では、1段を上へ0.17 m移動し、20°回転させて積み上げる。パーティクル例では、Scene TimeをSeedに接続して点を発生させ、Set Positionで落下と風を設定し、Delete Geometryで一定位置より下の点を消す。

## 裏取り・注意点

- 記事は、手順を英語の自動字幕・概要欄・映像のコマから記述したとしている。塔、らせん階段、消滅、風、乱れの設定は画面でも照合したとのこと。記事内で、手順の再現とGeometry入力接続時のクラッシュ有無は確認していないと明記されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- VFX DESK「Blender の Simulation Zone の仕組みと使い方」https://vfx-desk.com/articles/yt-pdkgx-gnvze 。記事はRichard YotのYouTube動画を紹介し、字幕と映像から手順を記述している。

## 変更履歴

- 2027-01-01: 初回登録
