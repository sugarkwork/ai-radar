---
name: "XREAL AURAのAndroid XRでAnchorSpaceを使い3Dコンテンツを永続化する方法"
genre: "article"
url: "https://1planet.co.jp/tech-blog/xreal-aura-android-xr-oneplanet-2612-13"
published: "2026-12-13"
flags: ["unverified"]
risk_notes: "投稿の紹介文と記事タイトルはAnchorSpaceによる永続化を示唆するが、確認した記事本文はAnchorSpaceを使わない手動追従方式を説明し、サンプルのアンカーは永続化していないと明記している。記事中には実機での確認手順と確認したとの記述があるが、これは著者の報告であり独立実測ではない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/tokufxug/status/2131935060647649419"]
fetched_at: "2026-12-27T06:35:54.937505+00:00"
---

# XREAL AURAのAndroid XRでAnchorSpaceを使い3Dコンテンツを永続化する方法

## テーマ

- XREAL AURA向けAndroid XRアプリで、ユーザーが位置決めしたパネルの姿勢からアンカーを作成し、パネルと3Dモデルを現実空間上の位置に配置する実装例。

## 著者の主張

- 著者は、MovableComponentで位置を決めたパネルの姿勢をPerceptionSpaceへ変換してAnchor.create()に渡し、anchor.stateを監視してActivitySpace上のPanelEntityの姿勢を更新する手順を紹介している。必要な権限、追跡状態を待つ処理、削除や実機での確認手順も記載。記事はAnchorSpace方式ではなく手動追従方式を採用し、サンプルのアンカーは永続化していないと説明している。

## 裏取り・注意点

- 記事本文に具体的なコード例と手順があるため、記事を手順の出典として扱う。本文の記載上、AnchorSpaceの子にエンティティを置く方式と、記事の手動追従実装は別方式。記事のタイトルおよび投稿文が示すAnchorSpaceによる永続化は、確認した本文の実装内容と一致しない。記事中の実機確認は著者による報告であり、独立検証は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 株式会社OnePlanet「XREAL AURAのAndroid XRでAnchorSpaceを使い3Dコンテンツを永続化する方法」

## 変更履歴

- 2026-12-27: 初回登録
