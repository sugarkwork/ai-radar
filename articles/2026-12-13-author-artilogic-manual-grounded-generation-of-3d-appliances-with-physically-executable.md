---
name: "ArtiLogic: Manual-Grounded Generation of 3D Appliances with Physically Executable Logic"
genre: "article"
url: "https://arxiv.org/abs/2612.20635"
published: "2026-12-13"
flags: ["unverified"]
risk_notes: "生成データセット、BDLコード、アセット生成パイプライン、TINKERベンチマーク、インタラクティブビューアは、確認時点の公式GitHub READMEで公開予定と記載されている。論文・プロジェクトページに記された性能値は著者らの評価報告であり、独立実測ではない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2133155185115734350"]
fetched_at: "2026-12-26T02:53:10.232427+00:00"
---

# ArtiLogic: Manual-Grounded Generation of 3D Appliances with Physically Executable Logic

## テーマ

- 取扱説明書と製品画像から、家電の形状だけでなく、可動部・着脱部品・操作に応じた制御ロジックを持つシミュレーション用アセットを構築するArtiLogicを紹介する論文。生成アセットを使う操作ベンチマークTINKERも扱う。

## 著者の主張

- 著者らによると、BDLの制御プログラムは部品の状態を読み取りアクチュエータへ指令し、物理シミュレータが部品の動きを計算する。複数エージェントで要求抽出、アセット構築、検証フィードバックを行い、200アセット・33種類の家電を生成したと報告している。TINKERは30家電の205タスクで予測と操作を評価する。公式プロジェクトページ記載の評価では、終端状態だけの判定を通過した実行の25.9%が、全操作列の判定では失敗した。これらの数値と効果は著者らの報告。

## 裏取り・注意点

- 論文の要旨、公式プロジェクトページの手法・評価説明、および著者の公式GitHub READMEを確認。READMEは公式実装のリポジトリと説明する一方、BDL・生成パイプライン、生成アセットデータセット、TINKER、ビューアを公開予定として列挙している。したがって、確認時点でREADMEから利用手順や配布済み成果物は確認できない。プロジェクトページには動作動画の説明とIsaac Simでの評価結果があるが、ここに記した評価は独立検証ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文: https://arxiv.org/abs/2612.20635
著者のプロジェクトページ: https://jz-wu.github.io/artilogic/
公式GitHub README: https://github.com/JZ-Wu/ArtiLogic

## 変更履歴

- 2026-12-26: 初回登録
