---
name: "DeepSeekの新しいオープンウェイトモデル、模擬ネットワーク侵入評価で首位と報道"
genre: "article"
url: "https://www.scmp.com/tech/big-tech/article/3378975/deepseeks-new-open-weight-ai-model-beats-rivals-able-hack-systems-23-us-cents"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "評価元Thoughtful Labの自己公表結果であり、独立検証済みとは確認できない。環境はLinuxとオープンソースアプリを稼働する15台未満の模擬ネットワークで、実環境の侵入率を示すものではない。13モデルは攻撃タスクを拒否して順位に含まれていないため、全モデルを同条件で比較した順位ではない。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2138488587251556369"]
fetched_at: "2026-12-31T05:26:10.222340+00:00"
---

# DeepSeekの新しいオープンウェイトモデル、模擬ネットワーク侵入評価で首位と報道

## テーマ

- South China Morning Postが、Thoughtful LabのCyberWarBenchによるAIエージェントの模擬企業ネットワーク攻撃評価を報じた記事。

## 著者の主張

- 記事はDeepSeek-V4.1-Flash-1214が攻撃評価で33.43/100点、Qwen4 Maxが28.22点だったと報じる。また、DeepSeekが公開サイトからVPN、ソース管理サーバーを経由してデプロイサーバーに到達した一試行の費用を0.23ドルと紹介している。これらは記事と評価元が報告するベンチマーク結果であり、実環境の攻撃成功率や一般的な費用を示すものではない。

## 裏取り・注意点

- CyberWarBenchの評価元ページでも、DeepSeek V4.1 Flash 1214の攻撃平均は33.43点、Qwen4 Maxは28.22点と記載され、0.23ドルの経路については5回中3回成功、5回合計2.54ドルと説明されている。評価元によれば、シナリオはLinux上のオープンソースアプリを使った15台未満の模擬ネットワークで、将来の拡張項目にWindowsとActive Directoryが挙げられている。13のフロンティアモデルは攻撃タスクを拒否しており、攻撃ランキングの比較範囲に含まれない。評価元自身の報告で独立検証は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: South China Morning Post, Chong Ming Lee, 2026-12-22。評価元: Thoughtful Lab, CyberWarBench: AI Agents on Offense and Defense.

## 変更履歴

- 2026-12-31: 初回登録
