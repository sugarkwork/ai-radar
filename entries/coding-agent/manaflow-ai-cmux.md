---
name: "cmux"
genre: "coding-agent"
url: "https://github.com/manaflow-ai/cmux"
repo: "manaflow-ai/cmux"
license: "unknown"
stars: 29285
language: "Swift"
created: "2026-01-28"
updated: "2026-12-22"
forks: 2776
open_issues: 16181
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 32065283
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135425574956830908"]
fetched_at: "2026-12-22T23:00:35.712373+00:00"
---

# cmux

## 出来ること

- 公式READMEによると、cmuxはlibghosttyを使うmacOS向けターミナルで、AIコーディングエージェント向けの通知リングと通知パネル、縦横タブ・分割、アプリ内ブラウザー、CLIとsocket APIを備えます。サイドバーにはGitブランチ、連携PR情報、作業ディレクトリ、待受ポート、最新通知文を表示できます。READMEはClaude Code Teamsを`cmux claude-teams`で起動できるとも説明しています。

## 目的・背景

- READMEの作者説明では、Claude CodeやCodexの複数セッションをGhosttyの分割ペインで運用する際、通知だけではどのセッションが入力待ちか把握しにくかったことが開発の背景です。作者はcmuxを特定のエージェント運用を強制しない、ターミナル・ブラウザー・通知・ワークスペース等の部品として説明しています。

## 依存関係

- READMEにはlibghosttyを使い、既存の`~/.config/ghostty/config`からテーマ、フォント、色を読み込むとあります。Homebrew経由の導入ではHomebrewが必要です。添付READMEに記載のない他の依存関係は不明です。

## 実行条件

- READMEに記載されたアプリはmacOS向けです。Homebrew cask、またはDMGからApplicationsフォルダーへドラッグして導入する手順が示されています。README添付内容では対応macOSバージョンやハードウェア要件は確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: READMEの日本語リンクが示されているが、これは文書の翻訳であり、アプリのUIや機能の日本語対応を裏付けない。機能上の日本語対応は不明。（出典: https://github.com/manaflow-ai/cmux）

## 最短手順

- Homebrewで導入する場合、READMEの手順は`brew tap manaflow-ai/cmux`に続けて`brew install --cask cmux`を実行します。DMGの場合は公式GitHub Releasesの最新DMGを開き、cmuxをApplicationsフォルダーへドラッグします。READMEによれば、初回起動時にmacOSが開発元確認を求めた場合は「Open」を選択します。

## 変更履歴

- 2026-12-22: 初回登録
