---
name: "WorldAtlas: World Generation toward World Intelligence の統一ベンチマーク"
genre: "article"
url: "https://arxiv.org/abs/2612.29238"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "論文に記載された評価結果・効果は著者らの報告であり、独立した再現や実用性は未確認。公式READMEにはLinux、NVIDIA GPU、Python 3.10以上などの条件や手順があるが、こちらでは実行確認していない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Wanhua_Ethan_Li/status/2134105978044063909"]
fetched_at: "2026-12-22T16:20:47.605624+00:00"
---

# WorldAtlas: World Generation toward World Intelligence の統一ベンチマーク

## テーマ

- 動画生成、カメラ条件付き生成、3D/4D生成、対話型ワールドモデルを、共通の次状態生成プロトコルで評価するベンチマーク論文。

## 著者の主張

- 論文は、5,000件の画像条件付き仕様と長期メモリ評価を含む枠組みを提示し、生成品質・時空間的一貫性・物理的妥当性・制御性などを測ると説明する。44モデル／バリアント、113回の評価を報告し、長時間評価では一部の制御精度やシーン復帰性能が低下したと述べる。これらは論文著者らによる報告である。

## 裏取り・注意点

- 公式リポジトリREADMEには、Linux・NVIDIA GPU・Python 3.10以上等の前提、環境構築、データ取得、manifest作成、モデル評価のCLI例が掲載されている。READMEのデータ分割説明では、公開評価用35%と非公開検証用65%に分かれ、公開データによる自己評価と公式検証を区別している。評価手順や結果の再現性・実用性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文・公開日: https://arxiv.org/abs/2612.29238
公式README・セットアップと評価手順: https://github.com/OpenEnvision/WorldAtlas

## 変更履歴

- 2026-12-22: 初回登録
