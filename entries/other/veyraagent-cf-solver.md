---
name: "CF-Solver"
genre: "other"
url: "https://github.com/VeyraAgent/cf-solver"
flags: ["malicious", "unverified"]
risk_notes: "CAPTCHAやアンチボットチャレンジを自動処理し、トークンやCookieを得る機能をREADMEが説明している。READMEは不正利用・無許可アクセスをしないよう明記。 READMEは教育目的・管理された検証用途とし、対象サイトの利用規約および適用法令の遵守を利用者に求めている。対応種類や「verified」の記述はREADME上の作者側の説明であり、独立した実機検証は未確認。"
repo: "VeyraAgent/cf-solver"
stars: 68
forks: 17
open_issues: 2
size_kb: 1437
language: "Python"
created: "2026-09-12"
updated: "2026-11-04"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 7
commit_cadence: "monthly"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/awe0_io/status/2130231600172642335"]
fetched_at: "2027-01-02T05:46:50.527791+00:00"
---

# CF-Solver

## 出来ること

- FastAPIプロセスにJSONリクエストを送り、Cloudflare Challenge、Turnstile、reCAPTCHAなどのチャレンジ処理を要求するセルフホスト型サイドカー。READMEは対応種類を55と記載し、ブラウザーを使う方式と、PoW・画像処理などブラウザーを使わない方式を列挙している。結果の例としてトークンやCookieを示す。

## 目的・背景

- READMEは、アンチボットチャレンジの仕組みを学び、管理された環境で自動化研究を行う教育目的のプロジェクトと説明している。対象サイトの利用規約と適用法令の順守を利用者の責任とし、不正利用や無許可アクセスを禁じている。

## 依存関係

- READMEの導入手順では install.sh がPython依存パッケージ、Chromium、Xvfb、Nodeサイドカー、ONNXモデルを導入すると説明している。Arkose用モデルは任意で、WITH_ARKOSE=1 を付けると取得すると記載。

## 実行条件

- READMEのバッジはPython 3.11以降と記載。run.sh でFastAPIをポート8877で起動し、ヘッドレス環境ではXvfbを自動起動すると説明している。READMEにある実行例はLinux系シェル構文。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone https://github.com/VeyraAgent/cf-solver && cd cf-solver`、`./install.sh`、`./run.sh`。起動後は `POST /solve` にJSONを送る例があり、Cloudflareの場合は `{"type":"cloudflare","url":"https://nowsecure.nl/"}` を提示している。

## 変更履歴

- 2027-01-02: 初回登録
