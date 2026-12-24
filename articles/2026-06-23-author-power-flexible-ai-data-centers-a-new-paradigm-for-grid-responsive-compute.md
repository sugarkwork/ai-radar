---
name: "Power-Flexible AI Data Centers: A New Paradigm for Grid-Responsive Compute"
genre: "article"
url: "https://arxiv.org/abs/2606.25098"
published: "2026-06-23"
flags: ["unverified"]
risk_notes: "実験結果や効果は論文著者の報告であり、ここでは独立検証していない。記載の構成・条件は論文中の実験環境に基づくため、他環境での実用性や再現性は未確認。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/arnaudmercier/status/2136162271369867652"]
fetched_at: "2026-12-24T18:28:35.315968+00:00"
---

# Power-Flexible AI Data Centers: A New Paradigm for Grid-Responsive Compute

## テーマ

- AIデータセンターを電力系統の状況に応じて消費電力を調整する負荷として運用するための構成と実験を扱う論文。

## 著者の主張

- 著者らは、系統信号を受けるインターフェース、ジョブ優先度に基づくワークロード制御、電力テレメトリと予測モデルを組み合わせた構成を説明している。実験では、130 kWのGPUクラスターでGPU電力制限や低優先度ジョブの延期を行い、短時間の負荷削減、長時間の出力抑制、炭素強度に応じた運用を評価した。また、別の推論環境では負荷を地理的に移す実験を記載している。これらの機能・結果は論文著者の報告である。

## 裏取り・注意点

- 論文本文には、グリッド信号、SLURM連携、GPU・ラック電力計測を用いた構成と実験条件が記載されている。arXivの公開メタデータでは初回提出日が2026-06-23、現行版v2の改訂日が2026-12-22。実験結果の独立検証や、異なる設備での再現性は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文本体（HTML版）: https://arxiv.org/html/2606.25098v2
arXiv書誌・提出履歴: https://arxiv.org/abs/2606.25098

## 変更履歴

- 2026-12-24: 初回登録
