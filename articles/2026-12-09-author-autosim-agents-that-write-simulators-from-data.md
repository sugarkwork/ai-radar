---
name: "AutoSim: Agents that write simulators from data"
genre: "article"
url: "https://pub.sakana.ai/autosim/"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "評価結果と適用例は記事に記載された著者側の報告であり、この確認では独立再現していない。実用上の再現性は未確認。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/SakanaAILabs/status/2130799656636391562"]
fetched_at: "2026-12-28T08:18:16.973229+00:00"
---

# AutoSim: Agents that write simulators from data

## テーマ

- 観測データから数値シミュレーションの実行可能なソースコードを探索・改良するエージェントシステムAutoSimの紹介。

## 著者の主張

- 記事によると、エージェントは候補プログラムを選び、方程式・境界条件・離散化・パラメータ推定を変更し、訓練データでパラメータを合わせた後、保留した検証データ上のロールアウトを評価して反復する。候補コードと評価記録を人が確認・編集できるとしている。著者は物理データセット20件でニューラルサロゲート、シンボリック回帰、進化的プログラム探索と比較したと報告し、長期ロールアウトの評価でAutoSimが優位だったと述べている。

## 裏取り・注意点

- 記事自体が手法と評価手順の一次資料。比較結果や共同研究の適用例は記事著者による報告で、ここでは独立実測していないため unverified。新しい問題への適用には、訓練・検証・テストのデータ分割、rollout入口（任意でfit(train)）、分野に即した評価指標、ドメイン知識が必要と記事に記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Sakana AI公式記事「AutoSim: Agents that write simulators from data」

## 変更履歴

- 2026-12-28: 初回登録
