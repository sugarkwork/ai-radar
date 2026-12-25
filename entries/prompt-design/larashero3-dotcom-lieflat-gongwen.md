---
name: "Lieflat Gongwen（公文写作 DNA）"
genre: "prompt-design"
url: "https://github.com/larashero3-dotcom/lieflat-gongwen"
license: "unknown"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿の「開源」表現に対し、READMEは非商用限定でOSIの意味でのオープンソースではないと明記している。 READMEによると著作権上の理由で元の102万字のコーパスは配布されず、統計値を第三者が直接再検証できない。工作方案・経験总结は標本数が少ない。投稿の「開源」という表現に対し、READMEはOSI準拠のオープンソースではなく非商用限定と明記している。 GitHub APIでライセンスを確認できていません。"
repo: "larashero3-dotcom/lieflat-gongwen"
stars: 3093
forks: 385
open_issues: 0
size_kb: 573
language: "Python"
created: "2026-09-02"
updated: "2026-11-11"
archived: false
commits_30d: 0
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ruyi3699/status/2123445696061755478"]
fetched_at: "2026-12-25T04:27:08.576528+00:00"
---

# Lieflat Gongwen（公文写作 DNA）

## 出来ること

- Codex、ClaudeCodeなどのagents.md互換Agent向けに、調研报告、领导讲话、工作意见、经验材料、工作方案、经验总结、党建・基层经验材料の7文種の執筆手順と参照資料を提供する。通知・请示・批复・函など固定様式の法定公文書は対象外。自検は文種と構造の明確な矛盾をエラーとし、その他の数値偏差は参考情報とする。内容の正確性、政治的表現、機密性は判定できないと著者は説明している。

## 目的・背景

- 著者は102万字の実際の公文書を統計分析し、句長、見出し、列挙などの特徴を文種別に整理したと述べている。元のコーパスは非配布。DNA文書、数値統計、合成作例22篇が付属し、作例は構造とリズムの参照用とされる。未確認の数値は捏造せずプレースホルダーにする方針。

## 依存関係

- READMEでは中核機能は依存ライブラリ不要、自検スクリプトはPython標準ライブラリのみを使用すると説明している。

## 実行条件

- agents.md互換Agentのskillsディレクトリにリポジトリ全体を配置する。自検にはPythonを使用する。READMEにOSとPythonの最低バージョンの指定はない。非商用利用・改変・再配布が許可され、再配布・改変時はライセンスまたはリンクの添付が必要。商用製品、有料執筆・コンサルティングへの利用には別途書面許諾が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをローカルのAgent用skillsディレクトリに配置する。文体族と文種を判定してパラメータ行を選び、対応する骨格公式と同文種のDNA文書・作例を読む。骨格を提示して確認を待ち、本文を執筆する。最後に自検を実行し、報告に従って修正する。

## 変更履歴

- 2026-12-25: 初回登録
