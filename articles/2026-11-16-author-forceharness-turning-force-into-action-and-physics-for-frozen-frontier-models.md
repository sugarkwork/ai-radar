---
name: "ForceHarness: Turning Force into Action and Physics for Frozen Frontier Models"
genre: "article"
url: "https://arxiv.org/abs/2611.21099"
published: "2026-11-16"
flags: ["unverified"]
risk_notes: "unverified。記載された性能値は論文著者の実験報告であり、独立した再現確認はしていない。実用性や他の機材・設定での再現性は未確認。公式READMEでは公開時に加えた実機経路の変更がハードウェア上で再検証されていないと説明されている。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2123023427476787450"]
fetched_at: "2026-12-24T02:41:06.529393+00:00"
---

# ForceHarness: Turning Force into Action and Physics for Frozen Frontier Models

## テーマ

- 画像だけでは分からない接触力を、重みを変更しないマルチモーダルモデルがロボット操作に利用するためのForceHarnessと、隠れた物理特性を扱う7タスクのMuJoCoベンチマークHiddenPhysを扱う。

## 著者の主張

- 著者らは、手先の力をセンサーまたは関節トルクから較正し、力を調整して接触イベントで終了するプリミティブをモデルの下で実行する設計を提示している。力の時系列は不確実性を伴う物理量に変換してモデルへ返す。著者らの報告では、手首力覚センサーを使わない実機でGPT-6 Astraの成功率が3.3%から90.0%に上がり、シミュレーションのForceBenchとHiddenPhysでも改善した。これらは著者らの実験結果であり、独立実測ではない。

## 裏取り・注意点

- arXivの論文ページでタイトル、著者、公開日、要旨を確認。Show Labの公式READMEでも、実機ではFranka FR3とPolymetisを用い、力プリミティブと物理量への変換を組み合わせる構成を確認した。READMEは公開版の実機経路に加えた設定読込とグリッパーインターフェースの変更が、ハードウェア上で未再検証と明記している。論文の性能値は特定の機材・タスク・実験条件に基づき、他環境での実用性や再現性は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文: https://arxiv.org/abs/2611.21099
著者グループの公式リポジトリREADME（構成と公開版の実機経路に関する注意の照合）: https://github.com/showlab/ForceHarness

## 変更履歴

- 2026-12-24: 初回登録
