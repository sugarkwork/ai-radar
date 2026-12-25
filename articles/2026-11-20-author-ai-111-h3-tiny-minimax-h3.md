---
name: "生成AI研究室(111) H3-Tiny——MiniMax H3の構造枝刈りと少ステップ蒸留"
genre: "video-gen"
url: "https://make-profit.net/2026/11/20/genai-lab-111-h3-tiny-structured-pruning-minimax-h3-ref2va-33b-to-17b-to-14b-adaln-rank-8-8-of-50-blocks-removed-no-training-few-step-6-steps-okd-recovery-apache-2-weights-34gb-28gb-nov-19-2026/"
published: "2026-11-20"
flags: ["unverified"]
risk_notes: "17Bの「学習なし」は枝刈り版についての作者の説明。FewStep版と14B OKD版には蒸留・回復学習がある。記事は実機未検証と明記しており、元の33Bとの品質同等性は確認できない。重みのライセンスには地域制限がある。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Phantom_202601/status/2123498223776227649"]
fetched_at: "2026-12-25T04:57:46.461384+00:00"
---

# 生成AI研究室(111) H3-Tiny——MiniMax H3の構造枝刈りと少ステップ蒸留

## テーマ

- MiniMax H3 Ref2VAの動画・音声同時生成用トランスフォーマーを構造枝刈りで33.1Bから17.1B、さらに14.0Bへ縮小するH3-Tinyの手法と推論要件を整理した記事。実用・再現性は未確認（unverified）。

## 著者の主張

- 17B枝刈り版ではAdaLN投影をrank 8で近似し、動画・音声トークンへの影響を測って音声側で重要なブロックを保護しつつ50個中8個（6〜11、13、15）を除去する。14B版はFFNを14336から9792チャネルに絞り、33B教師からの蒸留で回復するという。17B FewStep版は既定6ステップ。記事は17Bの重みを34.2GB、14Bを28GBと紹介している。

## 裏取り・注意点

- 公式READMEとモデルカードに、17Bの枝刈り手法、14BのOKD、FewStepの既定6ステップ（4以上）、公式H3のエンコーダ・VAE・プロセッサが必要なことを確認。READMEの推論例はdiffusers形式のベースモデルを指定し、--offloadを約110GB未満のGPU向けに案内する。校正用クリップを使う手順と、公開済みの除去計画を使いクリップを省く手順がある。コードはApache-2.0、重みはMiniMax H3 Community License。添付規約ではEU・英国・韓国・米国が適用地域から除外される。商用製品・サービスの年間収益が2000万米ドルを超える場合は別途事前書面許可が必要。作者のサンプルと品質評価は独立実測として扱っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事 https://make-profit.net/2026/11/20/genai-lab-111-h3-tiny-structured-pruning-minimax-h3-ref2va-33b-to-17b-to-14b-adaln-rank-8-8-of-50-blocks-removed-no-training-few-step-6-steps-okd-recovery-apache-2-weights-34gb-28gb-nov-19-2026/ ｜ 作者README https://github.com/fuyi25/MiniMax-H3-Tiny ｜ 17Bモデルカード https://huggingface.co/H3-Tiny/MiniMax-H3-Tiny-17B-Pruned-Ref2VA ｜ 14Bモデルカード https://huggingface.co/H3-Tiny/MiniMax-H3-Tiny-14B-OKD-Ref2VA-v0.1 ｜ 重みの規約 https://github.com/fuyi25/MiniMax-H3-Tiny/blob/main/LICENSE-MiniMax-H3

## 変更履歴

- 2026-12-25: 初回登録
