---
name: "NVIDIA Earth-2 Open Models Span the Whole Weather Stack"
genre: "article"
url: "https://huggingface.co/blog/nvidia/earth-2-open-models"
published: "2026-01-26"
flags: ["unverified"]
risk_notes: "Community Articleとして掲載されている。予測精度や従来モデルとの比較、実行時間に関する記述は記事内の著者側の説明であり、この記事だけでは独立検証や再現性を確認できない。Global Data Assimilationは記事公開時点で「Coming soon」とされており、公開状況はこの記事から確定できない。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/NVIDIAAI/status/2138365316371796162"]
fetched_at: "2026-12-31T15:32:51.229615+00:00"
---

# NVIDIA Earth-2 Open Models Span the Whole Weather Stack

## テーマ

- NVIDIA Earth-2のオープンな気象・気候モデル群を紹介し、データ同化、予報、ナウキャスティング、ダウンスケーリングなどを含む気象予測の構成を概説する。

## 著者の主張

- 記事は、StormScopeを用いるEarth-2 Nowcastingについて、米国本土を対象とするGOES衛星観測で学習され、0〜6時間先の局地的な嵐や危険気象をキロメートル解像度で予測すると説明する。Atlasを用いるEarth-2 Medium Rangeについては、70超の気象変数を対象に最大15日先を予測し、標準ベンチマークで主要な予報変数においてGenCastなどのオープンモデルを上回ると述べる。HealDAを用いるGlobal Data Assimilationについては、予報の初期条件をGPUで数秒で生成すると説明するが、記事では公開予定としている。推論パイプラインの作成にはEarth2Studio、学習にはPhysicsNeMoを案内している。これらの性能・効果の記述は記事の著者側の説明。

## 裏取り・注意点

- 記事自身が機能や手法を説明する一次資料であり、掲載日時は2026-01-26。記事はHugging Face上のCommunity Articleで、著者欄にNVIDIA所属者が表示されている。独立した実行結果や再現性はこの記事だけでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [NVIDIA Earth-2 Open Models Span the Whole Weather Stack](https://huggingface.co/blog/nvidia/earth-2-open-models)

## 変更履歴

- 2026-12-31: 初回登録
