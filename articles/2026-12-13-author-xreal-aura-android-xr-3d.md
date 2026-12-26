---
name: "XREAL AURAで動作するAndroid XRアプリでアンカーを作成して3D空間に配置する方法"
genre: "article"
url: "https://1planet.co.jp/tech-blog/xreal-aura-android-xr-oneplanet-2612-14"
published: "2026-12-13"
flags: ["unverified"]
risk_notes: "記事に記載されたXREAL AURA実機での検証結果と再現性は独立に確認していない。実際の動作・再現性は未確認。記事には2026-12-13と表示されている一方、投稿者は2026年12月14日の記事として紹介しているため、公開日は記事表示に基づく。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/tokufxug/status/2132285363481919841"]
fetched_at: "2026-12-26T21:28:25.562481+00:00"
---

# XREAL AURAで動作するAndroid XRアプリでアンカーを作成して3D空間に配置する方法

## テーマ

- XREAL AURA向けAndroid XRアプリで、ユーザーが動かしたパネルの位置にアンカーを作成し、パネルと3Dモデルを空間に配置する方法。AnchorSpaceを使わず、アンカーの状態を監視してPanelEntityの姿勢を更新する。

## 著者の主張

- 著者は、MovableComponentで位置決めしたPanelEntityの姿勢をPerceptionSpaceへ変換してAnchor.createに渡し、作成後はアンカーの状態に応じて姿勢をActivitySpaceへ変換してパネルに反映する手順を説明している。記事では、SCENE_UNDERSTANDING_COARSEとHEAD_TRACKINGの権限設定、TRACKING状態を最大10秒待つ処理、Space切り替え時の確認、Job・エンティティ・アンカー・モデルの解放も扱う。サンプルのアンカーは永続化されないと説明している。

## 裏取り・注意点

- 記事自体に設定例、コード例、操作手順、トラブル時の対処が掲載されているため、手順の一次資料として採用。著者はXREAL AURA実機での確認手順を記載しているが、その結果や実用性は独立に検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 株式会社OnePlanet 技術ブログ「XREAL AURAで動作するAndroid XRアプリでアンカーを作成して3D空間に配置する方法」。

## 変更履歴

- 2026-12-26: 初回登録
