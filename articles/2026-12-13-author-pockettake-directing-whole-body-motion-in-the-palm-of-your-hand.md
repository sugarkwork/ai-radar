---
name: "PocketTAKE: Directing Whole-Body Motion in the Palm of Your Hand"
genre: "3d-motion"
url: "https://arxiv.org/abs/2612.20783"
published: "2026-12-13"
flags: ["unverified"]
risk_notes: "論文の要旨と本文HTMLは、12種類の英語指示・各8 seedの評価でPocketTAKEが73/96、ARDYが64/96、Kimodoが68/96のcue checksに合格と記載。一方、公式プロジェクトページと連携GitHub READMEは同じ96件の比較をPocketTAKE 48/96と記載しており、数値が食い違う。対象となる評価版・集計の違いは確認できないため、性能比較の数値は論文とプロジェクトページで不一致と明記する。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2133162729233846478"]
fetched_at: "2026-12-25T22:53:03.845948+00:00"
---

# PocketTAKE: Directing Whole-Body Motion in the Palm of Your Hand

## テーマ

- PocketTAKEは、英語または中国語（Mandarin）の指示文、時間指定ポーズ、または両方から全身モーションを生成する研究システム。論文は、ポーズ制約、任意の足ロック表示補正、指の動きを補う別モデル、スマートフォン向けの別エクスポートを説明している。

## 著者の主張

- 論文では、OnePlus 10 Pro上で5秒分の身体と指のモーションを生成する時間を、新規の中国語指示で2.421秒、事前エンコード済み指示で0.498秒と報告。いずれも暖機後の測定で、全クリップ完成までの時間。指の動きは生成された身体に条件づけた別のHandPriorモデルで補完する構成と説明されている。論文の英語指示評価は開発用12指示・各8 seedで、PocketTAKE 73/96、ARDY 64/96、Kimodo 68/96のcue checks合格と記載。これは全指示内容の達成や一般化を示す評価ではない。

## 裏取り・注意点

- 論文本文では、入力指示・時間指定ポーズ・両者の併用を説明し、足ロックはサンプリング機構ではなく任意の表示補正として区別している。足接地確率の表示は実測接触や滑りの不存在を証明しない。電話での全身・指の測定は別エクスポートで行われ、デスクトップの主評価とは別の実験。公式プロジェクトページでは記録済みモーションアトラスを公開し、ライブ推論は未接続、コードとチェックポイントは公開予定と記載。論文とプロジェクトページ／READMEの評価数値に不一致があるため、性能値は著者側の資料間で整合していない。独立した再現実験は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文・要旨: https://arxiv.org/abs/2612.20783 （本文HTML: https://arxiv.org/html/2612.20783v1）。著者のプロジェクトページ: https://colddflame.github.io/pockettakes/。連携GitHub README: https://github.com/ColddFlame/pockettakes

## 変更履歴

- 2026-12-25: 初回登録
