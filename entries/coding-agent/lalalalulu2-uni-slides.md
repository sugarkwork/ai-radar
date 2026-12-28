---
name: "uni-slides"
genre: "coding-agent"
url: "https://github.com/lalalalulu2/uni-slides"
repo: "lalalalulu2/uni-slides"
license: "unknown"
stars: 28
language: "Python"
created: "2026-12-19"
updated: "2026-12-28"
forks: 4
open_issues: 0
commits_30d: 22
commit_cadence: "daily"
commits_90d: 22
size_kb: 7534
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿抜粋は152校の実テンプレートを主張するが、提示READMEは公開PPTX/POTXテンプレートを146/213校と記載。投稿の152という数はREADMEで確認できない。 投稿は152校のテンプレートをうたうが、提示されたREADMEでは公開テンプレートは146校分と記載されている。README記載の校数や圧測結果は作者の説明であり、独立確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/yttySs/status/2137566716410692070"]
fetched_at: "2026-12-28T17:41:31.813107+00:00"
---

# uni-slides

## 出来ること

- READMEによると、学校・組織名、出力形式、内容を指定して、該当するテンプレートに内容を組み込むAgent Skill。PPTX、オフラインHTML、LaTeX Beamerを出力できると説明されている。

## 目的・背景

- READMEは、汎用的なAI生成スライドの見た目や、学校のテンプレートを手作業で探して内容を移す手間を課題として挙げている。テンプレートが見つからない場合は独自デザインを生成せず、利用者に提供を依頼するとしている。

## 依存関係

- README記載の必須環境はuv。HTML出力にはNode.js、ページごとの画像確認にはLibreOfficeが必要（後者は任意）。手動の仮想環境作成やpip installは不要で、スクリプトが依存関係を準備すると説明されている。

## 実行条件

- READMEにはClaude Code、Antigravity、Codex、Cursor向けとある。npx skills add lalalalulu2/uni-slidesでの導入手順、およびリポジトリをクローンしてscripts/install_skill.shを実行する手順が掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、`npx skills add lalalalulu2/uni-slides`で導入し、Agentに学校名または組織名、形式、作成したい内容を伝える。例として「武汉大学のPPTX答辩演示文稿」の作成指示が示されている。

## 変更履歴

- 2026-12-28: 初回登録
