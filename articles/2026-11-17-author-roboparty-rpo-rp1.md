---
name: "RoboParty RPO・RP1の概要 - フルスタック・オープンソースの二足歩行ヒューマノイド"
genre: "3d-motion"
url: "https://note.com/npaka/n/n67239c9978ba"
published: "2026-11-17"
flags: ["unverified"]
risk_notes: "unverified。実機での実用性・再現性は未確認。記事のRP1 Proは30自由度だが、公式RP1 READMEには24・28・30・42自由度の構成が記載されている。機体構成とソフトウェアの対応版を確認する必要がある。販売条件・日本での入手性は確定できないため掲載しない。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/junya108/status/2122812072534892565"]
fetched_at: "2026-12-23T07:49:01.092483+00:00"
---

# RoboParty RPO・RP1の概要 - フルスタック・オープンソースの二足歩行ヒューマノイド

## テーマ

- RoboPartyのRPO・RP1について、機械設計、ROS 2による制御、強化学習、シミュレーションと実機展開の構成を紹介する。記事は設計データ取得、組み立て、計算機設定、校正、制御環境起動、学習済みポリシー展開の順に開発工程を整理している。

## 著者の主張

- npakaはRPOを組み立てや歩行制御の学習向け、RP1を高度な運動制御向け、RP1 Proを物体操作研究にも適した構成として紹介する。学習工程としてIsaac Labでの学習、MuJoCo等での検証、実機への展開を挙げている。速度や稼働時間はメーカー公称値として扱っている。

## 裏取り・注意点

- 公式のroboparty_train READMEはRPO・RP1の学習、評価、ポリシー出力とRSL-RLを記載し、MJWarpを標準、PhysXを別環境として説明する。roboparty_deploy READMEはROS 2、モーター、IMU、推論を記載する。記事のRP1向け手順整備中という説明を全構成に一律適用する根拠は確認できない。公式RP1 READMEは複数の自由度構成を列挙しており、対象機体と版の照合が必要。deployのRoboParty独自部分は原則GPL-3.0-onlyで、第三者部分には別条件がある。実機の転倒等に備えた安全対策が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事：https://note.com/npaka/n/n67239c9978ba
公式機体概要：https://github.com/Roboparty/RP1
公式学習環境：https://github.com/Roboparty/roboparty_train
公式制御環境：https://github.com/Roboparty/roboparty_deploy

## 変更履歴

- 2026-12-23: 初回登録
