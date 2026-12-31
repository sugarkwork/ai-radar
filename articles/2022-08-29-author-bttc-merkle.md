---
name: "BTTCのチェックポイント機構とMerkleハッシュの提出・確認"
genre: "article"
url: "https://doc.bt.io/docs/validator/core-components/checkpoint"
published: "2022-08-29"
flags: ["unverified"]
risk_notes: "公式資料の更新表示は2022-08-29です。投稿者が述べるRootChainManagerのleaf構成、チェックポイント範囲、証明サイズ、およびBitTorrent v2との数値比較は、この資料では確認できません。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/joejossy_12/status/2138081777415520544"]
fetched_at: "2026-12-31T21:43:06.623742+00:00"
---

# BTTCのチェックポイント機構とMerkleハッシュの提出・確認

## テーマ

- BTTCのチェックポイント機構。Merkle hashの提出、検証、TRONメインネットでの提出成功確認を説明する公式技術資料。

## 著者の主張

- 投稿者はBitTorrent v2のpiece proofとBTTCのチェックポイント証明を比較し、証明サイズが近いと報告しています。BitTorrent torrentの解析・root再構成・改変検出は投稿者自身の実行結果としています。BTTC側の証明サイズはチェックポイント範囲からの計算であり、withdrawalを実行した結果ではないと明記しています。

## 裏取り・注意点

- 公式資料は、提案者がproposer addressとMerkle hashを含むcheckpointを送り、他のproposerが検証してMerkle hashをstateに追加し、次のproposerがTRONメインネット上で前回の提出成功を示すacknowledgment transactionを送る流れを説明しています。投稿者の比較対象となるBTTCのleaf構成、証明サイズ、対象チェックポイント範囲はこの資料に記載されておらず、公式資料による裏付けは確認できません。資料のページには最終更新日2022-08-29とあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [BTTC公式 Checkpoint Mechanism](https://doc.bt.io/docs/validator/core-components/checkpoint)

## 変更履歴

- 2026-12-31: 初回登録
