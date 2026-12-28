---
name: "生成AI研究室(172) AnyFlow 2.0を2枚挿しで——34%短く、RAMは減らず、同じseedでも出力は同一でない。それと、basis headが効いていない疑い"
genre: "article"
url: "https://make-profit.net/2026/12/09/genai-lab-172-anyflow-2-0-4-step-one-gpu-vs-two-gpus-rtx-5060-ti-16gb-x2-h3-multigpu-dual-capacity-488s-to-320s-minus-34-pct-ram-61gib-unchanged-same-seed-not-identical-anyflow2-basis-head-not-applied/"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "記事末尾の2026-12-20追記によると、当初の2枚構成ではGPU0側の200層からAnyFlow2 LoRAが外れており、488秒対320秒の速度比較は無効。修正版の比較は1枚467.9秒、2枚396.7秒と報告されている。いずれも記事著者の環境での報告で、独立実測ではない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Phantom_202601/status/2130432210494947751"]
fetched_at: "2026-12-28T23:48:52.974565+00:00"
---

# 生成AI研究室(172) AnyFlow 2.0を2枚挿しで——34%短く、RAMは減らず、同じseedでも出力は同一でない。それと、basis headが効いていない疑い

## テーマ

- ComfyUIでAnyFlow 2.0をRTX 5060 Ti 16GB 1枚・2枚構成で動かした際の設定、測定、出力差と、公式ノードのbasis headが実行時に適用されない可能性を調べた記事。

## 著者の主張

- 著者は、H3-MultiGPUのDUAL_CAPACITY構成で実行し、ノード順やRAM監視条件などを記録している。記事公開時点では1枚488.3秒、2枚320.5秒と報告したが、後日の追記で2枚側のGPU0にAnyFlow2 LoRAが適用されていなかったと判明し、この速度比較は無効と訂正。修正版では同じ乱数条件で1枚467.9秒、2枚396.7秒と報告している。basis headについても、ComfyUIがtransformer_optionsを位置引数で渡す一方、記事で調べたwrapperはキーワード引数だけを参照するため適用されない可能性を説明し、後日の追記で修正後のログを報告している。

## 裏取り・注意点

- 一次資料として記事本文を確認。設定、コード上の推論、測定値、後日の訂正はいずれも記事著者による記述であり、独立した再現確認はしていない。初期の速度差は記事自身が無効と訂正しているため、性能比較の根拠には使わない。手順や調査上の手がかりを読むためのナレッジ記事として掲載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [記事本文](https://make-profit.net/2026/12/09/genai-lab-172-anyflow-2-0-4-step-one-gpu-vs-two-gpus-rtx-5060-ti-16gb-x2-h3-multigpu-dual-capacity-488s-to-320s-minus-34-pct-ram-61gib-unchanged-same-seed-not-identical-anyflow2-basis-head-not-applied/)

## 変更履歴

- 2026-12-28: 初回登録
