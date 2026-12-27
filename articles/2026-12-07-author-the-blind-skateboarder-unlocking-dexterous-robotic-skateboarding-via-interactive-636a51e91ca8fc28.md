---
name: "The Blind Skateboarder: Unlocking Dexterous Robotic Skateboarding via Interactive Perception"
genre: "3d-motion"
url: "https://arxiv.org/abs/2612.11084"
published: "2026-12-07"
flags: ["unverified"]
risk_notes: "論文では4技能の定量評価はシミュレーション上の結果で、実機の8技能は定性的な実演に限られ、実機の定量評価は今後の課題とされている。投稿文の79 cmから4.29 m、10.56秒という数値は確認した論文本文に見当たらず、ここでは採用していない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/masahirochaen/status/2137142940334178593"]
fetched_at: "2026-12-27T12:58:28.746748+00:00"
---

# The Blind Skateboarder: Unlocking Dexterous Robotic Skateboarding via Interactive Perception

## テーマ

- Unitree G1を用いた、視覚やボード位置センサーに依存しないヒューマノイドのスケートボード技能学習。

## 著者の主張

- 著者らは、関節位置・速度、慣性計測、過去の行動の履歴だけを実行時の方策入力とし、接触による動きの差から技ごとに必要な足場を探す「funneling curriculum」を提案している。PPOによる各技能の学習にはIsaac Labを使い、評価はMuJoCoで行ったと記載。4技能（mounting、manual、ollie、pop shove-it）の各100初期条件におけるシミュレーション成功率は75%、89%、91%、73%。全8技能を実機に展開したが、実機の定量評価は今後の課題としている。

## 裏取り・注意点

- arXiv本文で確認できるのは、論文記載の学習構成、シミュレーション評価、実機技能の定性的な実演報告。実機での成功率は報告されていない。投稿文にあるボード長79 cmから4.29 m、10.56秒の歩行継続という数値は、確認した論文本文では裏付けられなかった。論文の手法・結果は著者らの報告であり、独立した実機再現を示すものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv:2612.11084 論文ページ](https://arxiv.org/abs/2612.11084)

## 変更履歴

- 2026-12-27: 初回登録
