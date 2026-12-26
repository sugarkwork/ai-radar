---
name: "MiniMax H3向けTemporal Upscaler V2の3-pass構成と実行設定"
genre: "article"
url: "https://x.com/hiwise_aigc/status/2132850978860974434"
published: "2026-12-15"
flags: ["unverified"]
risk_notes: "3-pass構成、7.49–7.62 GBのピークVRAM、処理時間、画質比較は投稿者の報告で、独立した再現確認はできていない。投稿本文には各モデル・LoRAの配布元や版、ワークフローJSON、実行環境の詳細がなく、同条件での再現性は未確認。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hiwise_aigc/status/2132902500680466540"]
fetched_at: "2026-12-26T07:44:38.325738+00:00"
---

# MiniMax H3向けTemporal Upscaler V2の3-pass構成と実行設定

## テーマ

- MiniMax H3の動画生成でTemporal Upscaler V2を3-pass適用したという投稿者の構成メモ。

## 著者の主張

- 投稿者は、Minimax-H3-Hybrid-DMAD-PDMD_int8にTemporal Upscaler V2を3-pass適用し、wushu_action_v7（0.70）とMotion_Repair_V2（0.45）を併用、block_cacheとシャープ化を無効、spark_keepを25%に設定したと報告。出力は1344×768で、19秒の動画を4区間連結。1区間あたり3分28秒〜3分54秒、ピークVRAM 7.49〜7.62 GB、OOMなしと述べている。比較結果や映像品質の評価も投稿者自身の報告。

## 裏取り・注意点

- 投稿に具体的な設定と数値があるため手順候補として有用。ただし、これらの実行結果や画質効果を独立に確認できる資料、完全なワークフロー、モデル・LoRAの版および配布先は確認できていない。環境や入力条件が揃わない場合の再現性は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象投稿（著者本人の実測報告）: https://x.com/hiwise_aigc/status/2132850978860974434

## 変更履歴

- 2026-12-26: 初回登録
