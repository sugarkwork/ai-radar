---
name: "MiniMax H3 2GPU版ComfyUIのメモリ保護による停止と対策（生成AI研究室234）"
genre: "video-gen"
url: "https://make-profit.net/2026/12/20/genai-lab-234-minimax-h3-two-gpu-comfyui-memory-guard-false-stop-fix-dec-19-rtx-5060-ti-16gb-x2-ram-64gb-free-ram-dipped-to-2-0gb-for-an-instant-guard-killed-comfyui-new-rule-trim-working-set-below-4g/"
published: "2026-12-20"
flags: ["unverified"]
risk_notes: "作者報告。12月20日の追記では本番でLoRA設定の欠落と修正後の保護停止1回も報告されている。記事記載の閾値を他環境へ適用した際の実用性・再現性は未確認。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Phantom_202601/status/2134429661463769459"]
fetched_at: "2026-12-21T13:56:54.046680+00:00"
---

# MiniMax H3 2GPU版ComfyUIのメモリ保護による停止と対策（生成AI研究室234）

## テーマ

- Windows上のMiniMax H3 2GPU版ComfyUIで、起動プログラムのRAM保護が生成を停止する際の調査と設定変更。停止時は起動側のmemory guardログを先に確認する。

## 著者の主張

- 作者はRTX 5060 Ti 16GB×2、RAM 64GB環境で、0.5秒間隔の監視が瞬間的な空きRAM低下を検知して停止したと報告。起動プログラムを変更し、空き4GB未満でEmptyWorkingSetを最大10秒に1回実行、2GB未満が15秒継続した場合に停止、0.7GB未満またはコミット余裕14GB未満では即停止とした。変更前のファイルを.bak_20261219で保存し、空きRAMと整理回数を記録する。検証環境では5本完走と報告。

## 裏取り・注意点

- 記事の12月20日追記では本番の8・20ステップ完走後、GPU0側のLoRA欠落を修正。修正後の生成中ではなくモデル読み込み中に保護が1回作動し、再試行では再現しなかったと報告。2GB未満が15秒続く条件の実地確認は未実施。独立実測はなく、起動プログラムの変更コード自体は記事に掲載されていない。作者は他のAIを閉じて使用するよう記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Phantom「生成AI研究室(234)」2026年12月20日公開。対策表、確認結果、12月20日の続報を参照。

## 変更履歴

- 2026-12-22: 初回登録
