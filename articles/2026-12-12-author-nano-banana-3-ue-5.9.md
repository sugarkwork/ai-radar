---
name: "Nano Banana 3の一枚絵から欄間メッシュを作り、UE 5.9で透かしの影を出す手順"
genre: "article"
url: "https://x.com/KanaWorks_AI/status/2131571665981378568"
published: "2026-12-12"
flags: ["unverified"]
risk_notes: "0.27pxの位置ずれ、ポリゴン数、画質や再現性などの制作結果は投稿者の報告であり、独立検証されていない。公式資料はVSMがNaniteの詳細形状から影を生成できることを説明する一方、ライトごとのCPU・GPU・メモリ負荷やエリアライト影の近似も記載している。投稿のシーンでの効果・性能は未確認。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/KanaWorks_AI/status/2131571665981378568"]
fetched_at: "2026-12-27T12:52:56.272397+00:00"
---

# Nano Banana 3の一枚絵から欄間メッシュを作り、UE 5.9で透かしの影を出す手順

## テーマ

- Nano Banana 3で作った欄間の画像から高さマップと穴あきメッシュを作り、Unreal Engine 5.9でライティングと影を設定する制作手順。

## 著者の主張

- 投稿者は、画像の外周6pxを内側の画素で補正し、高さ値0.06未満を穴として抜くPythonスクリプトで欄間メッシュを生成したと説明。GLBで書き出してUEにNaniteメッシュとして取り込み、透かしを通す灯りではMegaLights Shadow MethodをVirtual Shadow Mapに設定したという。寸法、深さ、面取り幅、ポリゴン数、ライト色温度やMovie Render Queueのサンプル数も投稿内に記載されている。これらの制作値・結果は投稿者の報告。

## 裏取り・注意点

- Epic公式のUE 5.9資料では、MegaLightsの影方式としてRay TracingまたはVirtual Shadow Mapを選択でき、VSMはNaniteの簡略化されていない形状から影を生成できると説明されている。一方、VSMにはライトごとのCPU・GPU・メモリ負荷があり、エリアライトの影は近似となる。投稿にあるメッシュ生成手順や数値、実際の影の改善、再現性は独立に確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 投稿者の技術メモ: https://x.com/KanaWorks_AI/status/2131571665981378568
Epic Games公式「MegaLights in Unreal Engine 5.9」: https://dev.epicgames.com/documentation/unreal-engine/megalights-in-unreal-engine?lang=en-US

## 変更履歴

- 2026-12-27: 初回登録
