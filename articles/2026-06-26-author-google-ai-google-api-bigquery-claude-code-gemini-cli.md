---
name: "GoogleがAIエージェント向けスキルを公式公開。Google広告APIやBigQueryの知識をClaude CodeやGemini CLIに追加できる"
genre: "article"
url: "https://signalz.jp/news/google-skills-agent-repository"
published: "2026-06-26"
flags: ["unverified"]
risk_notes: "記事の公開日（2026-06-26）時点の説明には、現行READMEと異なる点があります。記事は広告関連4スキル、全55スキル、外部PR不可としていますが、確認したREADMEには広告カテゴリに複数のスキルが掲載され、外部貢献を歓迎するとあります。記事中の「最新仕様に基づくコード生成」や自動化の効果は記事の説明であり、独立した動作・効果の確認はありません。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/signalz_jp/status/2132611982893445474"]
fetched_at: "2026-12-26T12:44:05.955586+00:00"
---

# GoogleがAIエージェント向けスキルを公式公開。Google広告APIやBigQueryの知識をClaude CodeやGemini CLIに追加できる

## テーマ

- GoogleのAgent Skillsリポジトリを、Google広告APIやBigQueryを扱うAIコーディングエージェントで利用する方法と活用例。

## 著者の主張

- 著者は、Agent Skillsを使うとエージェントがGoogle製品の仕様を参照し、広告スクリプトやBigQueryクエリなどを提案できると説明しています。記事はClaude Codeで `npx skills add google/skills` を実行し、表示された一覧からスキルを選ぶ手順を掲載しています。これは記事に記載された手順であり、効果の独立検証を意味しません。

## 裏取り・注意点

- Google公式READMEでも `npx skills add google/skills` によるインストールが案内され、選択スキル・対象エージェント・インストール範囲を選べると記載されています。READMEにはNode.js/npm/npxの前提もあります。記事の広告スキル数、総スキル数、外部PRに関する記述は確認した現行READMEと食い違うため、記事公開時点の説明として扱ってください。記事とREADMEの更新時点が異なること、生成されるコードの正確さや運用上の効果は確認されていないことに注意してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・公開日: https://signalz.jp/news/google-skills-agent-repository
Google公式リポジトリREADME: https://github.com/google/skills

## 変更履歴

- 2026-12-26: 初回登録
