---
name: "XREAL AURAで動作するAndroid XRアプリでAnchorSpaceを使って3Dコンテンツを現実空間に固定する方法"
genre: "article"
url: "https://1planet.co.jp/tech-blog/xreal-aura-android-xr-oneplanet-2612-12"
published: "2026-12-12"
flags: ["unverified"]
risk_notes: "記事内のサンプル実装の実用性・再現性は独立確認していない。記事本文に記載されたサンプルのアンカーは永続化されず、アプリのセッション破棄後は失われる。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/tokufxug/status/2131575703216980423"]
fetched_at: "2026-12-27T13:41:22.470091+00:00"
---

# XREAL AURAで動作するAndroid XRアプリでAnchorSpaceを使って3Dコンテンツを現実空間に固定する方法

## テーマ

- XREAL AURA向けAndroid XRアプリでAnchorSpaceを使い、3Dコンテンツを現実空間の位置に固定する方法を解説する記事。

## 著者の主張

- 記事は、アンカーの作成とAnchorSpaceへの関連付けを通じて3Dコンテンツを現実空間に配置する実装手順を紹介している。

## 裏取り・注意点

- Android公式API資料では、AnchorSpaceは現実空間の位置または面に対するPoseを追跡し、その子エンティティをその位置に保つSpaceEntityと説明されている。またAnchorSpace自身へのsetPose、setScale、parent設定はUnsupportedOperationExceptionになる。記事内サンプルの実機動作や再現性は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文とAndroid公式AnchorSpace APIリファレンスを参照。

## 変更履歴

- 2026-12-27: 初回登録
