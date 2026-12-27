---
name: "How I steered Claude agents to build a 3D robot from one piece of concept art"
genre: "article"
url: "https://x.com/i/article/2131129165805924352"
published: "2026-12-10"
flags: ["unverified"]
risk_notes: "採点値、制作結果、ツールの効果は記事著者の報告で、独立検証は確認できていない。記事自身が、最終テクスチャは最終形状ではなくround 9の形状に適用されたままと記している。記事記載の手順の実用性・再現性は未確認。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/nagi_aiwatch/status/2131960423226445973"]
fetched_at: "2026-12-27T04:54:17.638646+00:00"
---

# How I steered Claude agents to build a 3D robot from one piece of concept art

## テーマ

- コンセプトアート1枚からBlender上でゲーム用ロボットを作る、作者のエージェント運用手順。作者は画像から3Dを生成するAIやメッシュ生成器を使わず、BuilderエージェントがPythonスクリプトで部品単位に組み立てたと説明している。

## 著者の主張

- 作者によると、Builderは毎回同じ18台のカメラでモデルを撮影してコンセプトアートと比較し、別の新規Reviewerが12部品を採点して修正案を出す。改善が停滞した際、元絵の腕を部品ごとに色分けし、面の折れ目を緑線で示したところ、次のラウンドで描き込みに沿った部品形状になったという。承認した部品は凍結し、意図しない変更は承認済みレンダーと照合して戻す。AnyPainterでのテクスチャ作業では、摩耗や汚れの理由を先に設定してから配置させたと述べる。目標の9点には達せず、作者は見た目への介入が採点値より大きく変化したと振り返っている。

## 裏取り・注意点

- 記事本文に、制作手順、利用ツール、作者が報告した採点値や作業結果が記載されている。記事は手順を知るための一次資料として掲載する。採点値と効果は作者の報告であり、独立実測や再現確認済みの結果ではない。記事ではモデルを420万三角形のソースモデルと説明し、リトポロジー・リグ・アニメーションは後編の対象としている。また、最終テクスチャはround 9の形状に適用された状態と明記されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 作者本人の記事。公開日と記事本文を確認できる掲載ページ: https://inspirationworld.ai/en/academy/psdwizzard-robot-concept-art 。記事が手順資料として案内するMarkdown: https://github.com/kenneth705/hero-skills/tree/main/articles/bruiser-part-1 。関連スキルリポジトリのREADMEには、Blender 5.2を前提に書かれたスキル、Blender MCP、AnyMachine、AnyPainter、Python依存関係などが記載されている: https://github.com/kenneth705/hero-skills 。

## 変更履歴

- 2026-12-27: 初回登録
