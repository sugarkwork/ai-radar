---
name: "AshMoTV-H3-StyleSuite：MiniMax H3向け画風転写ノードの構成と設定"
genre: "article"
url: "https://make-profit.net/2026/12/09/genai-lab-170-ashmotv-h3-stylesuite-training-free-style-transfer-minimax-h3-video-image-28-nodes-shared-attention-style-tokens-auto-style-director-vlm-4-regimes-vfx-mask-stop-motion-frame-hold-anti-re/"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "ノードの機能・効果、必要条件、設定値は記事がREADMEとdocsに基づいて紹介した内容。記事著者は実測未実施と明記しており、実用性・再現性は未確認。配布先の公式資料との独立照合は確認できていない。"
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/Phantom_202601/status/2130415609079095643"]
fetched_at: "2026-12-28T23:59:57.533678+00:00"
---

# AshMoTV-H3-StyleSuite：MiniMax H3向け画風転写ノードの構成と設定

## テーマ

- ComfyUIでMiniMax H3の映像・画像に画風を適用するとされるAshMoTV-H3-StyleSuiteについて、記事が紹介するノード構成、ワークフロー、設定とトラブル対処を整理する。

## 著者の主張

- 記事によると、Style Tokensで画風の概念情報を条件文に加え、Shared Attentionで筆致・質感などを扱う2経路をAuto Style Directorが設定する。Qwen3-VL-4Bによる画風4分類、V2V・T2V・VFXマスク置換・Frame Holdを使うストップモーション・Anti-Reference・人物固定・H3-ImageのT2I/I2Iなどの用途を挙げている。記事は映像ワークフローの既定値として20ステップ、H3-Imageの設定例としてShared Attentionのend_percent=0.65を紹介し、人物や顔の画風混入などへの調整例も記載する。これらは記事が資料から整理した説明で、独立した実測結果ではない。

## 裏取り・注意点

- 記事には具体的な構成と設定例、症状別の対処があり、手順の出典として利用できる。記事著者自身が実測未実施と述べているため、実機での動作、効果、再現性は未確認。紹介された機能や性能は著者の資料解釈として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文「AshMoTV-H3-StyleSuite——学習なしで画風・素材・照明を移す、H3の映像と画像のための28ノード」

## 変更履歴

- 2026-12-29: 初回登録
