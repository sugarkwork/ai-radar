---
name: "nb3-pixel-craft"
genre: "coding-agent"
url: "https://github.com/cayden970207/nb3-pixel-craft"
repo: "cayden970207/nb3-pixel-craft"
license: "unknown"
stars: 1986
language: "Python"
created: "2026-12-13"
updated: "2026-12-27"
forks: 230
open_issues: 6
commits_30d: 29
commit_cadence: "daily"
commits_90d: 29
size_kb: 54852
archived: false
flags: ["unverified"]
risk_notes: "READMEの確認できた範囲では、対応エンジン、コードと画像素材それぞれのライセンス条件、Nano Banana 3の利用条件や料金を確定できない。作者の説明に基づく機能・費用の記載であり、独立した実機検証は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dogahack/status/2137428718008029617"]
fetched_at: "2026-12-28T07:46:41.748292+00:00"
---

# nb3-pixel-craft

## 出来ること

- AIエージェントへの指示から、キャラクターやペットなどのピクセルアート素材を作る。READMEでは、キャラクターの歩行や複数方向のスプライトシート作成、猫・犬・子豚・狐などのペット制作を説明している。

## 目的・背景

- 絵を描く技能がなくても、ゲーム向けの人物・ペット・場所・服などをAIエージェントに作らせることを目的としている。READMEは、掲載された街や公園などの画像の一部が作者自身のゲームのスクリーンショットで、リポジトリに含まれる素材ではないと説明している。

## 依存関係

- READMEによると、ローカルでプログラムを実行できるAIエージェントが必要。描画画像の生成にはNano Banana 3へ接続する手段が必要で、エージェント内の画像ツール、APIキー、または画像を手動保存できるWebページが例示されている。

## 実行条件

- README記載の導入例は `npx skills add cayden970207/nb3-pixel-craft`。描画画像の生成を使う場合はNano Banana 3への接続が必要。対応OS、対応エンジン、具体的な実行環境の全条件は、確認できたREADME範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 利用するAIエージェントに `npx skills add cayden970207/nb3-pixel-craft` で導入する。2. 作りたい素材を自然文で指示し、最初に小さなテストを作らせる。3. 結果を確認して修正を伝え、残りの方向やアクションを作らせる。キャラクターの例では、まず1枚の見た目を確認し、次に1方向の歩行を確認してから他方向へ進む手順が示されている。

## 変更履歴

- 2026-12-28: 初回登録
