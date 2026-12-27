---
name: "Checkpoint Forensics 2: Mainland Blackwell Clusters, Disguised B300s, and Six Chinese AI Labs"
genre: "article"
url: "https://unemploymentlabs.com/checkpoint-forensics-2"
published: "2026-12-12"
flags: ["unverified"]
risk_notes: "技術的な結果とハードウェア推定は著者の報告で、独立実測・再現は未確認。著者自身も、GPU台数・地域・費用の推定には仮定があり国全体の集計や確定した下限ではないと説明している。検証手順の一部は外部依存物を取得するため、この記事の記述だけでは安全性や再現性を確認できない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/NFT_Chen/status/2131962574979863017"]
fetched_at: "2026-12-27T06:10:17.855787+00:00"
---

# Checkpoint Forensics 2: Mainland Blackwell Clusters, Disguised B300s, and Six Chinese AI Labs

## テーマ

- 公開されたAIモデルの重みや性能ログ、GPU profilerファイルから、モデル初期化に使われたGPU世代やGPU識別子、記録上のリージョン名を調べるフォレンジック手法を説明する記事。

## 著者の主張

- 著者は、PyTorch CUDA経路でGPUのSM数が乱数列の配置間隔に残すパターンを使い、モデル重みと再生成した初期値を比較する方法を記載している。TencentとAlibabaのモデルについて152 SM構成との一致を報告し、Alibabaの性能ログではGPU UUIDとworker名の対応を集計したとしている。記事には、記録の照合や重み比較を行う検証用アーカイブの手順もある。これらは著者による調査結果の報告である。

## 裏取り・注意点

- 記事の公開日は本文冒頭に2026年12月12日と記載され、12月15日の更新履歴がある。記事は推定上の限界も明示している。GPUの記録上の名前は物理的な設置場所を確定せず、重みの指紋は初期化時のハードウェアを示す根拠であって、同じ機材で学習したことを証明しない。台数・費用の数値は仮定を置いたシナリオ推定で、国全体の調査結果ではない。記載されたコマンドや分析結果は独立に実行・検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [記事本文と公開日](https://unemploymentlabs.com/checkpoint-forensics-2)

## 変更履歴

- 2026-12-27: 初回登録
