---
name: "NVIDIA Sports Intelligence Playbooks"
genre: "article"
url: "https://nvidia.github.io/sports-intelligence-playbooks/latest/"
published: "2026-11-03"
flags: ["unverified"]
risk_notes: "手順や性能に関する記述はNVIDIAの公式ドキュメントおよびREADMEに基づく説明で、ここでは実機での動作や再現性を独立検証していません。"
type: "article"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/tokufxug/status/2122147621410398501"]
fetched_at: "2026-12-20T09:23:15.835407+00:00"
---

# NVIDIA Sports Intelligence Playbooks

## テーマ

- NVIDIAのスポーツ映像・音声を扱うマルチモーダルモデル向けPlaybooks。公式記事は、データ準備からSFT/LoRA、推論、評価、最適化、デプロイまでの参照ワークフローを案内しています。

## 著者の主張

- NVIDIAは、NeMo AutoModelとMegatron-Bridgeの学習レシピ、スポーツ動画・音声向けの解像度やフレームサンプリング設定、MCQおよびLLM-as-a-judgeによる評価、推論・デプロイ手順を提供すると説明しています。記事とREADMEでは、参照モデルに対するレシピのテストや、条件を調整した場合の性能についても述べています。これらは公開者の説明です。

## 裏取り・注意点

- 同名のNVIDIA公式リポジトリREADMEを照合しました。READMEもデータ準備からSFT/LoRA、推論、評価までの構成と2種類の学習スタックを案内し、記事の概要と整合します。READMEはNeMo 26.06系コンテナ、GPUを使う起動例、参照モデルへの互換性条件を記載しています。コード・公開ドキュメントのライセンスはApache-2.0とREADMEに記載されています。記事内の手順や性能主張は独立に実行・検証していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [公式Playbooks記事](https://nvidia.github.io/sports-intelligence-playbooks/latest/) · [公式NVIDIAリポジトリREADME](https://github.com/NVIDIA/sports-intelligence-playbooks)

## 変更履歴

- 2026-12-20: 初回登録
