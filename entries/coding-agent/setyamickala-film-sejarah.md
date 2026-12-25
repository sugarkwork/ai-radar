---
name: "film-sejarah"
genre: "coding-agent"
url: "https://github.com/setyamickala/film-sejarah"
repo: "setyamickala/film-sejarah"
license: "MIT"
stars: 34
language: "Python"
created: "2026-12-23"
updated: "2026-12-23"
forks: 8
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 26816
archived: false
flags: ["unverified"]
risk_notes: "The README says the workflow was tested with Claude Code on macOS using an OpenAI-compatible intermediary. It explicitly says Muse Code, OpenAI Codex, and the official Meta API dialect have not been tested. The reported end-to-end results are the author's claims, not independent verification."
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/superfang119/status/2136429360488059265"]
fetched_at: "2026-12-25T19:33:19.096551+00:00"
---

# film-sejarah

## 出来ること

- READMEによると、AI動画クリップから60秒〜10分の映画風短編を作るAgent Skillsパッケージ。エージェントが事実確認、物語・各クリップの指示作成、編集、タイトル、合成音楽、ナレーションのミックス、最終MP4のレンダリングを進行する。動画生成はMuse Video 2または利用者のエンドポイント上の別モデル、静止画は画像モデルを使い、映像編集や音楽合成などはリポジトリ内のコードで行う。READMEには5分のMalin Kundang作例と複数の映画データ例が記載されている。これらの実績・機能説明はREADMEの記述であり、独立検証はしていない。

## 目的・背景

- 歴史、王朝、人物、伝説を題材に、AI生成クリップをエージェントで構成して映画風短編にまとめるための手順とコードを提供する。READMEでは、第三者の写真・動画・音楽をダウンロードせず、画像は新規生成、音楽はサンプルなしで合成すると説明している。

## 依存関係

- README記載の要件はNode 18以降、Python 3、ffmpeg、ChromeまたはChromium。動画・画像・テキストモデルへのアクセスが必要で、Meta公式API用のMODEL_API_KEY、またはOpenAI互換中継用のOPENAI_API_KEYとOPENAI_BASE_URLを使う。ナレーション分割にはwhisper-cliとggmlモデルが必要。

## 実行条件

- Skillフォルダー名をfilm-sejarahにして、Claude Code、Muse Code、またはOpenAI Codex向けの場所に配置する手順がREADMEにある。READMEはClaude CodeをmacOS上でOpenAI互換中継経由で使ったと報告し、Muse Code、OpenAI Codex、Meta公式APIのklip.pyでの利用は未テストとしている。日本語での利用可否や各エージェントでの互換性は、READMEから確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、リポジトリを各エージェントのSkillフォルダーへcloneし、Skillフォルダー内にnpm install --prefix <skillの場所>を実行してレンダラーを導入する。API認証情報をプロジェクトの.envに設定したうえで、エージェントに題材・尺・画面比率などを指示する。READMEによると、エージェントは予算と所要時間を提示し、最初に1クリップを試した後、残りの生成に進む前に承認を待つ。

## 変更履歴

- 2026-12-25: 初回登録
