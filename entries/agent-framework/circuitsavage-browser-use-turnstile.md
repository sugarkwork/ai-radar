---
name: "browser-use-turnstile"
genre: "agent-framework"
url: "https://github.com/CircuitSavage/browser-use-turnstile"
repo: "CircuitSavage/browser-use-turnstile"
license: "MIT"
stars: 1
language: "Python"
created: "2026-10-17"
updated: "2026-12-19"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 3
size_kb: 27
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された手順・機能説明に基づく登録です。独立した実機検証は未確認です。PeakのAPIキーが必要で、料金・無料枠の記載はREADME上の提供者説明です。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/awe0_io/status/2130231600172642335"]
fetched_at: "2027-01-02T05:47:58.250639+00:00"
---

# browser-use-turnstile

## 出来ること

- browser-useエージェントに `solve_cloudflare_turnstile` アクションを登録し、現在のページからsitekeyを取得してPeakへ送り、返されたトークンをフォームへ設定する仕組みです。READMEによると、`turnstile.render()` の記録、`[data-sitekey]`、Cloudflare iframe、resource timingの順にsitekeyを探します。提供者のREADMEでは、通常のフォームでは初回実行で足りる場合があり、ページ側コールバックが必要な場合はbrowser-use 1.xで `reload=true` を使う手順が説明されています。

## 目的・背景

- READMEは、Turnstileがブラウザー操作を止めてフォーム送信できない場面で、トークンをブラウザー外で取得してエージェントのアクションとして扱う目的を説明しています。対応・効果の説明はリポジトリ作者によるもので、独立した動作確認は未確認です。

## 依存関係

- README記載の依存先は `browser-use` とPeakのsolver APIです。Peak APIキーを環境変数 `PEAK_API_KEY` で渡すか、登録関数へ直接渡します。browser-use 1.xでは、アクション登録時とAgentの両方に同じ `Browser` を渡す例が示されています。

## 実行条件

- READMEはPython 3.11以上を必要条件として記載しています。browser-use 1.xおよび0.13の利用方法を説明し、`Browser("chromium")`、`Browser("chrome")`、`Browser(cdp_url=...)` を対象例として挙げています。Browser Use Cloudの `Browser()` は同製品にsolverがあるため、このパッケージの対象外と説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install browser-use-turnstile` を実行します。
2. browser-use 1.xでは `Browser("chromium")` と `Tools()` を作り、`register_turnstile_action(tools, browser=browser)` を呼びます。環境変数 `PEAK_API_KEY` を設定します。
3. 同じ `browser` と `tools` を `Agent(...)` に渡して `await agent.run()` を実行します。
4. ページがTurnstileの確認を認識しない場合、READMEは1.xでアクションを `reload=true` でもう一度呼ぶ手順を案内しています。ページ再読み込みで入力済みフォーム値が消えるため、再入力が必要との説明があります。

## 変更履歴

- 2027-01-02: 初回登録
