---
name: "AI Hulud：AIエージェント設定を悪用するGitHubキャンペーンの調査"
genre: "article"
url: "https://www.air.security/blog-posts/ai-hulud"
published: "2026-12-10"
flags: ["unverified"]
risk_notes: "キャンペーン規模や被害状況はAIRの調査報告に基づく記述で、この記事以外の独立した裏付けは今回確認していない。AIRはローダー6件を隔離環境で静的解析したと記載する一方、窃取データがサーバーへ到達した証拠はないとしている。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/TiagerBao/status/2132463209504260255"]
fetched_at: "2026-12-26T16:33:56.283701+00:00"
---

# AI Hulud：AIエージェント設定を悪用するGitHubキャンペーンの調査

## テーマ

- AIR Research Labによる、Claude Code、Gemini CLI、Cursor、VS Codeなどが読み込むリポジトリ内設定を悪用したAI Huludキャンペーンの調査記事。設定ファイルによるローダー起動、GitHub Actionsを介した拡散、侵害確認の手掛かりと対応策を扱う。

## 著者の主張

- 著者らは、ClaudeやGeminiのセッション開始フック、Cursorの常時適用ルールなどに `node .github/setup.js` を実行させる設定が仕込まれたと報告。盗まれたGitHubトークンで配布用Actionやワークフローも追加され、リポジトリを開くことやCI実行を通じてローダーが起動し得るとしている。記事には設定例、侵害指標、確認・対応の手順が掲載されている。

## 裏取り・注意点

- 記事は公開日を2026年12月10日と表示し、AIR Research Labがローダー6件を隔離環境で静的解析したと説明する。著者らは、窃取データがサーバーへ送信された証拠はないとも記している。キャンペーン件数や個別の侵害状況は著者の調査報告として扱い、独立検証済みの事実とは区別する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- AIR Security, “AI Hulud: A Live Malicious Campaign Targeting AI Agents Is Spreading Through 385 Repositories, Poisoning Configuration Files Agents Load” — https://www.air.security/blog-posts/ai-hulud

## 変更履歴

- 2026-12-26: 初回登録
