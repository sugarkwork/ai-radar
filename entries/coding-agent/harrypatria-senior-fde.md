---
name: "senior-fde"
genre: "coding-agent"
url: "https://github.com/Harrypatria/senior-fde"
repo: "Harrypatria/senior-fde"
license: "MIT"
stars: 216
language: "Python"
created: "2026-12-15"
updated: "2027-01-01"
forks: 74
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 12374
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明および掲載された検証結果は作者側の記述。ここでは独立した再現確認をしていない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/TheArthiAI/status/2137500309782245700"]
fetched_at: "2027-01-01T23:12:25.841908+00:00"
---

# senior-fde

## 出来ること

- READMEによると、11個のagent skillで、実装前に仕様を作成する作業フローをClaude Code、Cursor、Codex、Gemini等の開発エージェントに導入する。READMEにはClaude Code向け一括インストール、他エージェント向けのskillsフォルダ参照方法、複数の業務領域のshowcaseが記載されている。機能説明と検証結果はREADMEに記載された作者側の情報。

## 目的・背景

- READMEは、エージェントが仕様を固める前に修正へ進み、誤った実装をする問題を抑えるため、仕様作成のゲートを設けるものとして説明している。

## 依存関係

- README記載のスタックはPython 3.11、FastAPI、Streamlit 1.68.0、Mermaid、Node 20。showcase実行例では各例のディレクトリでrequirements.txtをインストールしてStreamlitを起動する。

## 実行条件

- READMEにはClaude Codeで `npx senior-fde install` を実行し、その後 `/using-senior-fde` を使う手順がある。ChatGPT／Codex等ではリポジトリをcloneし、`skills/using-senior-fde/SKILL.md` の内容をsystem／developer messageとして提示する方法が記載されている。グローバル導入は `npm install -g senior-fde` に続けて `senior-fde install`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeでは `npx senior-fde install` を実行し、続けて `/using-senior-fde`。ChatGPT／Codex等ではリポジトリをcloneし、`skills/using-senior-fde/SKILL.md` の内容をsystem／developer messageとしてbriefとともに渡す。

## 変更履歴

- 2027-01-02: 初回登録
