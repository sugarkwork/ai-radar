---
name: "CamLoop4D: Controllable 4D Scene Generation by Closing the Camera Loop between Generation and Reconstruction"
genre: "3d-motion"
url: "https://arxiv.org/abs/2612.08009"
published: "2026-09-09"
flags: ["unverified"]
risk_notes: "論文および作者のREADMEに記載された手順・性能値であり、独立した実行検証はしていない。READMEはコードが開発中と記載し、生成分岐の例ではAC3Dがテキスト入力、SEVAが単一画像とプリセット軌道を扱う。投稿文の「単一画像＋指定経路」全体がREADMEの使用例で確認できるわけではない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2130799669156475219"]
fetched_at: "2026-12-28T07:44:12.367475+00:00"
---

# CamLoop4D: Controllable 4D Scene Generation by Closing the Camera Loop between Generation and Reconstruction

## テーマ

- テキストまたは単一画像を条件に、指定カメラ軌道に沿う動画を生成し、その動画を同じカメラ情報で4Dシーンとして再構成するCamLoop4Dの研究論文。動的シーンは時間とともに変化する3D Gaussianで表現する。

## 著者の主張

- 論文は、動画生成器と再構成器が同一のPlücker軌道テンソルを共有することで、両段階の間の姿勢再推定を不要にすると説明する。再構成には6個の固定se(3)運動基底と学習可能な非剛体基底を組み合わせる。著者らはiPhoneベンチマークの比較で最良のPSNR/SSIMを報告し、RTX 3090 1台で960×720・80フレームの生成に約40分、再生20 FPSと記載している。これらは論文著者の実験報告である。

## 裏取り・注意点

- 作者のREADMEには、AC3D（テキスト＋カメラ姿勢）とSEVA（単一画像＋プリセット軌道）の生成例、Linux環境向けの実行案内、再構成のPython 3.10環境・依存関係・学習コマンド、および軌道生成・変換・検査スクリプトが記載されている。READMEはコードを開発中としている。投稿文の単一画像と任意指定経路の組み合わせや、性能値の独立再現は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文: https://arxiv.org/abs/2612.08009
作者の公式README（実装・利用手順）: https://github.com/lihao1477024473/CamLoop4D

## 変更履歴

- 2026-12-28: 初回登録
